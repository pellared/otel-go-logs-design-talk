---
theme: default
title: A tale of designing OpenTelemetry Go Logs
favicon: ./favicon-32x32.png
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

<style>
/* Ensure presenter notes are visible. */
.dark .prose {
  color: white;
}
.light .prose {
  color: black;
}
</style>

<h1>
A tale of designing<br>
<strong>
<span class="text-orange">Open</span>
<span class="text-blue">Telemetry</span>
Logs
</strong>
</h1>

by Robert Pająk

<https://pellared.github.io/otel-go-logs-design-talk>

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <a href="https://github.com/pellared/otel-go-logs-design-talk" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
Welcome to my talk, which I prepared this morning in just a few hours.
Unfortunately, our second speaker is not feeling well and cannot be with us today.
Therefore, I decided to share some insights I learned while designing the OpenTelemetry Go Logs API.
Since I started preparing this talk at 10:00 AM today, it may be chaotic.
However, I hope it will still provide value and be better than having no talk at all.
-->

---
layout: center
---

# `whoami`

<div class="text-2xl text-left mx-auto space-y-6 max-w-3xl">
<v-clicks>

‍💻 [@pellared](https://github.com/pellared) on GitHub

💼 Software Engineer at [Splunk a Cisco company](https://www.splunk.com)

🔧 [OpenTelemetry Go](https://github.com/open-telemetry/opentelemetry-go) maintainer and [Specification](https://github.com/open-telemetry/opentelemetry-specification) sponsor

🌴 Contributing to OTel Logs since Nov 2023

<div class="text-lg mt-8 opacity-80">
  <strong>Disclaimer:</strong> Non-native English speaker.<br/>
</div>
</v-clicks>
</div>

<!--
Hello, I am Robert Pająk.

[click] You can find me on GitHub as pellared, probably creating some issue or opening yet another pull request.

[click] I'm a Software Engineer at Splunk (a company acquired by Cisco), which means I get paid for contributing to open source.

[click] I am an OpenTelemetry Go maintainer and Specification sponsor.

[click] I've been contributing to OpenTelemetry Logs since November 2023.

[click] I am not an English native speaker.
But if something is not clear, don't blame my English.
It simply means I have no idea what I am talking about.
Or that I am bad at reading.
-->

---
layout: center
---

# `init()`

<div class="text-2xl text-left mx-auto space-y-6 max-w-3xl">

<v-clicks>

📚 OpenTelemetry Logs

⚡  Designing Logs API

</v-clicks>

</div>

<!--
This talk is going to cover the following topics:

[click] what is OpenTelemetry, how you can emit logs and why we need an OpenTelemetry Logs API,

[click] OTel Go Logs design decisions.
-->

---
layout: center
---

<h1 class="flex gap-2">
<code>uname</code>
<span class="flex gap-2">
  <img src="./opentelemetry-logo-nav.png" alt="OpenTelemetry" class="h-10" />
  <strong>
    <span class="text-orange">Open</span>
    <span class="text-blue">Telemetry</span>
  </strong>
</span>
</h1>

<div class="text-2xl text-left mx-auto space-y-6 max-w-3xl">

<v-clicks>

A **framework** for generating, processing, and exporting telemetry data:

📊 **traces** - distributed request flows

📈 **metrics** - numerical measurements over time

📝 **logs** - timestamped records

🔍 **profiles** - performance profiling data

<div class="text-xl mt-8 text-orange">
  One standard to observe them all 💍
</div>

</v-clicks>

</div>

<!--
For those who might be new to OpenTelemetry, let me give you a quick overview.

[click] OpenTelemetry is a framework for generating, processing, and exporting telemetry data.
It provides a unified approach to observability across different signals such as

[click] traces

[click] metrics

[click] logs

[click] profiles

[click] The beauty of OpenTelemetry is that it gives you one standard way to instrument your applications, regardless of the language or backend you're using.
Whether you're sending data to Jaeger, Prometheus, Splunk, or any other observability platform, OpenTelemetry provides the common foundation.
-->

---
layout: center
class: text-center
---

<h1>
<strong>
<span class="text-orange">Open</span>
<span class="text-blue">Telemetry</span>
Logs
</strong>
Data Model
</h1>
<div class="text-2xl text-left mx-auto space-y-6 max-w-3xl">
<v-clicks>

```json {1-2|3-5|6-7|8|9-14|15-19|20-22}
"Timestamp": "2023-11-15T09:15:20.250Z",
"ObservedTimestamp": "2023-11-15T09:15:20.251Z", 
"TraceId": "b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3",
"SpanId": "c1d2e3f4a5b6c7d8",
"TraceFlags": 1,
"SeverityText": "ERROR",
"SeverityNumber": 17,
"Body": "Exception occurred while fetching user data",
"Attributes": {
  "exception.type": "java.sql.SQLTransientConnectionException",
  "exception.message": "Connection timeout after 3000ms",
  "user.id": "alice",
  "db.operation": "select"
},
"Resource": {
  "service.name": "user-service",
  "service.version": "1.5.2", 
  "deployment.environment": "staging"
},
"InstrumentationScope": {
  "Name": "org.example.user.controller.UserController"
}
```


<span class="text-xl mb-6 text-orange">
  Not just strings with timestamps.
</span>
<span class="mt-8 text-xl font-bold text-blue">
  Logs that carry context.
</span>

</v-clicks>
</div>

<!--
In OpenTelemetry, a log record isn't just a string with a timestamp. It's a structured piece of telemetry with:

[click] timestamps when it happened and when it was captured

[click] trace context for correlation magic

[click] proper severity level

[click] actual log message or payload

[click] any additional metadata or log fields

[click] Resource allows identifying the software that emitted the log record

[click] Instrumentation scope containing information about the source code that emitted the log record

[click]
This isn't just making your regular logging more complicated.

[click]
It is structured logging that actually integrates with your traces.

-->

---
layout: center
---

# complex data

<div class="mb-8">
  <div class="text-2xl text-blue mb-4">
    <code class="text-orange">Attribute</code> and <code class="text-orange">Body</code> values can be complex
    (<code class="text-green">AnyValue</code>).
  </div>
  
  <div class="text-2xl">
    <code class="text-green">AnyValue</code> can be one of:
  </div>
</div>

<div class="grid grid-cols-1 gap-4 max-w-4xl mx-auto text-xl">
<v-clicks>

<div class="flex items-center gap-4 p-4 bg-gray-800 rounded-lg border-l-4 border-blue">
  🔤 <span class="font-mono text-blue">primitive value</span> <span class="text-gray">(<code>string</code>, <code>int</code>, <code>bool</code>, <code>double</code>)</span>
</div>

<div class="flex items-center gap-4 p-4 bg-gray-800 rounded-lg border-l-4 border-green">
  📋 <span class="font-mono text-green">array of AnyValue</span>
</div>

<div class="flex items-center gap-4 p-4 bg-gray-800 rounded-lg border-l-4 border-purple">
  🗂️ <span class="font-mono text-purple">map of string to AnyValue</span>
</div>

<div class="flex items-center gap-4 p-4 bg-gray-800 rounded-lg border-l-4 border-yellow">
  💾 <span class="font-mono text-yellow">byte array (BLOB)</span>
</div>

<div class="flex items-center gap-4 p-4 bg-gray-800 rounded-lg border-l-4 border-gray">
  ⚪ <span class="font-mono text-gray">empty value</span>
</div>

</v-clicks>
</div>

<!--
The Body and Attributes fields in OpenTelemetry logs can contain complex data structures.
Not just simple strings and numbers.
The value can be:

[click] primitive value like text, number or boolean value,

[click] an array of any value, meaning that the first item in an array can be a string and the second item can be an integer

[click] a map of string to any value, meaning you can compose any nested structure like a Matryoshka doll,

[click] or even a binary object,

[click] at last it can be nothing.

You can approximate it to something like BSON format.

-->

---
layout: center
---

# Complex values

```json
"gen_ai.request.model": "gpt-4-turbo",
"gen_ai.usage.input_tokens": 110,
"gen_ai.usage.output_tokens": 45,
"gen_ai.prompt": [
  {
    "role": "system",
    "content": "You are a helpful and knowledgeable AI assistant from Splunk."
  },
  {
    "role": "user",
    "content": "What is OpenTelemetry?"
  }
],
"gen_ai.completion": [
  {
    "role": "assistant",
    "content": "OpenTelemetry is an open-source observability framework for collecting telemetry data."
  }
]
```

<div class="mt-6 text-lg">
  <span class="text-green">✨</span> Rich, structured, meaningful data!
</div>


<!--
Here are some examples of complex attributes.

This means you can log entire payloads, complex error objects, or structured events without flattening them into strings.
-->

---
layout: section
---

# log vs event

<!--
OpenTelemetry distinguishes between Log Records and Event Records.

Log Record is for general-purpose logging, human-readable, "something happened."

Event Record is a well-defined occurrence with stronger semantics, "this specific thing happened."
-->

---
layout: statement
---

<h1>
An Event Record<br>
is a Log Record<br>
with an <span class="text-orange">event name</span><br>
and a <span class="text-blue">well-known structure</span>.
</h1>

<!--
An Event Record is a Log Record with an event name and a well-known structure.
-->

---
layout: center
---

<div class="grid grid-cols-2 gap-8 text-lg">

<div class="text-left">

### Log

```json
{
  "Body": "User logged in successfully",
  "SeverityNumber": 9,
  "SeverityText": "INFO", 
  "Attributes": {
    "user.id": "octobot"
  }
}
```

</div>

<div class="text-left">

### Event

```json
{
  "EventName": "user.login",
  "SeverityNumber": 9,
  "Attributes": {
    "user.id": "octobot"
  }
}
```

</div>

</div>

<div class="text-center mt-8 text-xl text-green">
  Same data model, different semantics.
</div>

<!--
Why the distinction?

Because not every log your application emits deserves to be treated like something meaningful.

Events are intentional, instrumented with purpose, not sprinkled around like debugging salt.

This matters because platforms can now treat Events as first-class citizens.

You can index them differently, correlate them intelligently, and maybe even generate useful alerts instead of just noise.
-->

---
layout: center
---

# How to emit logs in OpenTelemetry?

<div class="text-2xl text-left mx-auto space-y-8 max-w-4xl">

<v-clicks>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  📁 <div>
    <div class="font-bold text-blue">File stream capture</div>
    <div class="text-lg text-gray-300">Using OpenTelemetry Collector to capture log files</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  🌉 <div>
    <div class="font-bold text-green">Log bridge</div>
    <div class="text-lg text-gray-300">Using existing logging libraries (log4j, slog, etc.) with OTel bridge</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  🔧 <div>
    <div class="font-bold text-orange">Logs API</div>
    <div class="text-lg text-gray-300">Direct instrumentation using OpenTelemetry Logs API</div>
  </div>
</div>

</v-clicks>

</div>

<!--
There are three main ways to emit logs in OpenTelemetry:

[click] First, you can capture file streams using the OpenTelemetry Collector. 
This is great for existing applications that already write logs to files.
The Collector can tail these files and convert them to OpenTelemetry format.

[click] Second, you can use a log bridge with your existing logging library.
For example, if you're using log4j in Java or slog in Go, you can install a bridge that automatically converts your regular log statements into OpenTelemetry log records.
This is the most common approach because it requires minimal changes to existing code.

[click] Third, you can use the OpenTelemetry Logs API directly.
This gives you the most control and allows you to create rich, structured log records with all the OpenTelemetry features we just discussed.
This is what we'll be focusing on for the rest of this talk.
-->

---
layout: center
---

# Why we need OpenTelemetry Logs API?

<div class="text-2xl text-left mx-auto space-y-4 max-w-5xl">

<v-clicks>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  🌉 <div>
    <div class="font-bold text-blue">Log bridges need it</div>
    <div class="text-lg text-gray-300">Bridges translate existing logging calls to OpenTelemetry format</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  📚 <div>
    <div class="font-bold text-green">Library instrumentation independence</div>
    <div class="text-lg text-gray-300">Critical for libraries/frameworks to avoid coupling to specific logging libraries</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  🚀 <div>
    <div class="font-bold text-orange">First-class logging experience</div>
    <div class="text-lg text-gray-300">Direct API access without bridge overhead</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-purple">
  🔗 <div>
    <div class="font-bold text-purple">Cross-signal attribute reuse</div>
    <div class="text-lg text-gray-300">Share attributes and context between traces, metrics, and logs</div>
  </div>
</div>

</v-clicks>

</div>

<!--
Why do we actually need an OpenTelemetry Logs API? There are several compelling reasons:

[click] First, log bridges need it. When you use a bridge like the log4j appender or slog handler, 
they need to translate your regular logging calls into OpenTelemetry log records. 
The API provides the standardized interface for this translation.

[click] Second, it's critical for library and framework instrumentation. 
Libraries that want to add OpenTelemetry instrumentation need to avoid coupling to specific logging frameworks like log4j or logrus.
The Logs API provides a vendor-neutral way to emit telemetry without forcing applications to use a particular logging library.

[click] Third, it gives application developers a proper, first-class way to emit logs directly through OpenTelemetry.
You avoid the bridge overhead and get access to all the rich features of the OpenTelemetry data model without translation layers.

[click] Finally, it enables cross-signal attribute reuse. 
You can share attributes and context between your traces, metrics, and logs, 
creating a more cohesive observability experience where all signals are naturally correlated.
-->

---
layout: section
class: text-center
---

<h1>
Designing<br>
<strong>
<span class="text-orange">OTel </span>
<span class="text-blue">Go</span>
Logs API
</strong>
</h1>

<div class="text-2xl mt-8 opacity-75">
  Design decisions, trade-offs, and lessons learned
</div>

<!--
Now let's dive into the main part of this talk - the actual design decisions we made when implementing the OpenTelemetry Go Logs API.

I'll share some of the key challenges we faced, the trade-offs we considered, and the lessons we learned along the way.

This is where things get more technical and Go-specific.
Some insights will be valuable even if you're working with other languages.
-->

---
layout: center
---

# The Design Process

<div class="text-2xl text-left mx-auto space-y-4 max-w-5xl">

<v-clicks>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  🏗️ <div>
    <div class="font-bold text-blue">Previous prototype existed</div>
    <div class="text-lg text-gray-300">But this was about designing a proper, production-ready Logs API</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  🎯 <div>
    <div class="font-bold text-green">Define constraints and values with priorities</div>
    <div class="text-lg text-gray-300">Specification compliance, performance, user-friendliness</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-purple">
  🧪 <div>
    <div class="font-bold text-purple">Working prototype with benchmarks</div>
    <div class="text-lg text-gray-300">Proof of concept implementation to validate design decisions</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  📋 <div>
    <div class="font-bold text-orange">Design document</div>
    <div class="text-lg text-gray-300">Comprehensive markdown document explaining decisions and trade-offs</div>
  </div>
</div>

</v-clicks>

</div>

<!--
Our design process was quite structured and methodical.

[click] We had a previous prototype that was created long before, but this was about designing a proper, production-ready Logs API that would meet all our requirements.

[click] First, we defined our constraints and values with clear priorities. The key challenge was creating a performant API that was specification compliant with an intuitive and user-friendly design. Performance was seen as one of the most important characteristics for logging libraries in Go.

[click] We created a working prototype with extensive benchmarks. This wasn't just theoretical - we needed proof that our design decisions actually delivered the performance we promised. The benchmarks were inspired by slog's approach, since the Go team also prioritized speed and interoperability.

[click] We documented everything in a comprehensive design document - a markdown file that explains all our decisions, trade-offs, and rejected alternatives. This became our single source of truth and helped us think through edge cases.
-->

---
layout: center
---

# Constraints and Values

<div class="text-2xl text-left mx-auto space-y-8 max-w-5xl">

<v-clicks>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-red">
  🎯 <div>
    <div class="font-bold text-red">Specification compliance - MUST</div>
    <div class="text-lg text-gray-300">Backwards-compatible changes to the spec are acceptable</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  ⚡ <div>
    <div class="font-bold text-orange">High performance - CRITICAL</div>
    <div class="text-lg text-gray-300">Applications can emit enormous amounts of logs</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  🤝 <div>
    <div class="font-bold text-blue">User-friendliness - IMPORTANT</div>
    <div class="text-lg text-gray-300">Backwards-compatibility + similarity to other OTel APIs and slog</div>
  </div>
</div>

</v-clicks>

</div>

<!--
Before diving into specific design decisions, let me outline our core constraints and values, in order of priority.

[click] First and most important: specification compliance is a MUST. 
We have to follow the OpenTelemetry specification, but we noted that some parts of the specification can be changed in backwards-compatible ways if needed.
This gives us some flexibility while maintaining compliance.

[click] Second: high performance is CRITICAL for logs specifically. 
Unlike traces where you might have a few spans per request, or metrics that are aggregated, 
applications can emit an enormous amount of logs - hundreds or thousands per request in some cases. 
Performance isn't just nice-to-have, it's essential.

[click] Third: user-friendliness is IMPORTANT. 
This means two things: backwards-compatibility so we don't break existing code, 
and similarity to APIs that Go developers already know - specifically other OpenTelemetry APIs and the standard library's slog package.

These priorities guided every decision we made.
-->

---
layout: center
---

# Prototype Development

<div class="text-2xl text-left mx-auto space-y-6 max-w-5xl">

<v-clicks>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  🔄 <div>
    <div class="font-bold text-blue">Long-living draft PR</div>
    <div class="text-lg text-gray-300">Working prototype with "current" version always available for testing</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  📊 <div>
    <div class="font-bold text-green">Benchmarks inspired by slog</div>
    <div class="text-lg text-gray-300">Performance testing approach from Go standard library team</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  ⚖️ <div>
    <div class="font-bold text-orange">Every change validated</div>
    <div class="text-lg text-gray-300">Spec compliance, user-friendliness, and performance benchmarks</div>
  </div>
</div>

<div class="flex items-center gap-6 p-6 bg-gray-800 rounded-lg border-l-4 border-purple">
  🔬 <div>
    <div class="font-bold text-purple">Test, don't trust</div>
    <div class="text-lg text-gray-300">Every assumption validated with benchstat comparisons</div>
  </div>
</div>

</v-clicks>

</div>

<!--
Our development approach was very empirical and evidence-based.

[click] We maintained a long-living draft pull request with the current version of our prototype. 
This meant we always had a working implementation that people could test and experiment with.
It wasn't just theoretical design - it was real, runnable code.

[click] Our benchmarks were inspired by slog's approach. 
The Go standard library team had already solved similar performance challenges when designing slog, 
so we learned from their methodology and adapted their benchmarking techniques.

[click] Every single change and proposal was validated against our three core values. 
We checked specification compliance, evaluated user-friendliness, 
and most importantly, ran performance benchmarks to measure the impact.
No change was accepted without this validation.

[click] We had a strict rule: test, don't trust. 
Every assumption and design decision had to be verified with actual benchmarks.
We used benchstat extensively to compare performance between different versions and approaches.
If we thought something would be faster, we proved it. If we were wrong, we changed course.

This rigorous approach helped us avoid performance regressions and ensured our design decisions were based on data, not assumptions.
-->

---
layout: center
---

# Benchstat Comparison Example


```sh
$ benchstat old.txt new.txt
goos: linux
goarch: amd64
pkg: go.opentelemetry.io/otel/log/internal
cpu: Intel(R) Core(TM) i9-10885H CPU @ 2.40GHz

                        │    old.txt    │                 new.txt                  │
                        │    sec/op     │     sec/op      vs base                  │
Emit/writer/3_attrs-16     209.2n ± 11%     224.5n ±  9%     +7.26% (p=0.035 n=10)
Emit/writer/40_attrs-16    1.601µ ± 22%     3.176µ ±  8%    +98.44% (p=0.000 n=10)
Slog/3_attrs-16            214.2n ±  9%     209.1n ±  3%     -2.40% (p=0.035 n=10)
Slog/10_attrs-16           618.9n ± 11%    1195.5n ±  8%    +93.15% (p=0.000 n=10)

                        │    old.txt     │                 new.txt                 │
                        │      B/op      │     B/op      vs base                   │
Emit/writer/3_attrs-16      48.00 ± 0%       48.00 ± 0%         ~ (p=1.000 n=10) ¹
Emit/writer/10_attrs-16     88.00 ± 0%      408.00 ± 0%  +363.64% (p=0.000 n=10)
Slog/3_attrs-16             0.000 ± 0%       0.000 ± 0%         ~ (p=1.000 n=10) ¹
Slog/10_attrs-16            209.0 ± 0%      1168.0 ± 0%  +458.85% (p=0.000 n=10)

                        │   old.txt    │                new.txt                 │
                        │  allocs/op   │  allocs/op   vs base                   │
Emit/writer/3_attrs-16    4.000 ± 0%      4.000 ± 0%         ~ (p=1.000 n=10) ¹
Emit/writer/10_attrs-16   7.000 ± 0%      8.000 ± 0%   +14.29% (p=0.000 n=10)
Slog/3_attrs-16           0.000 ± 0%      0.000 ± 0%         ~ (p=1.000 n=10) ¹
Slog/10_attrs-16          1.000 ± 0%      5.000 ± 0%  +400.00% (p=0.000 n=10)
```

<!--
This is a real example of benchstat output that we used to validate design decisions.

You can see the comparison between different approaches.

This is exactly what "test, don't trust" looks like.

Every major design decision was backed by similar benchstat comparisons.
-->



---
layout: center
class: text-center
---

# Design Document

<div class="text-2xl mt-8 mb-12">
  <span class="text-orange">Most design decisions</span> are documented
</div>


<div class="text-xl space-y-6 max-w-4xl mx-auto">
  <div class="p-6 bg-gray-800 rounded-lg border border-gray-600">
    <a href="https://github.com/open-telemetry/opentelemetry-go/blob/main/log/DESIGN.md">
      <div class="font-mono text-blue text-lg mb-4" hover:bg="white op-10">
        github.com/open-telemetry/opentelemetry-go/blob/main/log/DESIGN.md
      </div>
    </a>
    <div class="text-left text-gray-300 space-y-2 text-base">
      <div>📋 <strong>Our constraints</strong> - performance, spec compliance, user-friendliness</div>
      <div>⚖️ <strong>Trade-offs we considered</strong> - design decisions and their implications</div>
      <div>❌ <strong>Rejected alternatives</strong> - what we didn't choose and why</div>
      <div>🔧 <strong>Implementation details</strong> - technical specifics and rationale</div>
    </div>
  </div>
</div>


<div class="text-lg mt-12 opacity-75">
  Want to dive deeper? Check out the full design document!
</div>

<!--
If you want to understand the full reasoning behind our design decisions, everything is documented in our design document.

This isn't just a brief overview - it's a comprehensive analysis of our constraints, the trade-offs we considered, all the alternatives we rejected and why, plus detailed implementation explanations.

The document also served a crucial practical purpose: it helped us avoid checking the same proposals multiple times and provided a clear record of what proposals had already been validated. This prevented us from going in circles and ensured we didn't waste time re-evaluating ideas we'd already tested and rejected.
-->

---
layout: center
class: text-center
---

# Logger.Emit - The Hot Path

<div class="text-2xl mt-8 mb-8">
  <span class="text-orange">The most critical part</span> of the Logs API
</div>

<div class="text-xl space-y-6 max-w-4xl mx-auto">
  <div v-click class="p-6 bg-gray-800 rounded-lg border-l-4 border-red">
    <div class="font-bold text-red text-xl mb-3">🔥 Performance Critical</div>
    <div class="text-gray-300 text-base space-y-2">
      <div>• Calls to <code class="text-orange">Emit</code> are supposed to be on the <strong>hot path</strong></div>
      <div>• Applications can call this method thousands of times per second</div>
      <div>• Every nanosecond and allocation matters</div>
    </div>
  </div>
  
  <div v-click class="p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
    <div class="font-bold text-blue text-xl mb-3">🎯 Design Challenges</div>
    <div class="text-gray-300 text-base space-y-2">
      <div>• Accept complex <code class="text-green">AnyValue</code> types efficiently</div>
      <div>• Support variable number of attributes without allocations</div>
      <div>• Maintain type safety and user-friendliness</div>
    </div>
  </div>
</div>

<!--
Let me talk about Logger.Emit - this is arguably the most critical part of the entire Logs API.

[click] This method sits on the hot path. When I say hot path, I mean applications might call this method thousands of times per second during normal operation. Every nanosecond matters, every allocation counts.

[click] The design challenges are significant. We need to accept complex AnyValue types efficiently - remember those nested maps and arrays I showed earlier. We need to support a variable number of attributes without forcing allocations. And we need to maintain type safety and user-friendliness throughout all of this.

The pressure is enormous because if we got this wrong, we'd either have an unusably slow API or we'd compromise on the rich data model that makes OpenTelemetry logs special.
-->

---
layout: center
---

# Initial Prototype API

<div class="text-xl space-y-8 max-w-5xl mx-auto">

<v-clicks>

```go
type Logger interface {
    Emit(ctx context.Context, options ...LogRecordOption)
}
```

<div class="text-lg space-y-4">

```go
// Usage example.
logger.Emit(ctx, log.WithAttributes(
    attribute.String("operation", "main"),
))
```

</div>

<div class="p-4 bg-gray-800 rounded-lg border-l-4 border-orange">
  <div class="font-bold text-orange mb-2">🔧 Options-based approach</div>
  <div class="text-gray-300">Flexible, familiar pattern from elsewhere in OTel</div>
</div>

<div class="p-4 bg-gray-800 rounded-lg border-l-4 border-red">
  <div class="font-bold text-red mb-2">⚠️ Performance concerns</div>
  <div class="text-gray-300">Allocations for variadic arguments conflicted with zero-allocation goals</div>
</div>

</v-clicks>

</div>

<!--
Our journey started with this prototype API from PR #3606. We initially chose an options-based approach because it felt familiar - we used similar patterns elsewhere in OpenTelemetry.

[click] The usage was clean and flexible. You could pass various options to configure your log record, building it up piece by piece with method chaining.

[click] This approach had some nice properties. It was familiar to anyone who had used other OpenTelemetry APIs. It was flexible - you could easily add new options without breaking existing code.

[click] But we had a problem. The variadic arguments pattern creates allocations - every time you call Emit with options, Go has to allocate a slice to hold those arguments. This directly conflicted with our zero-allocation goals for high-performance applications.

So we moved to a different approach - one that would give us the flexibility we needed while meeting our performance requirements.
-->

---
layout: center
---

# Logger.Emit Signature

<div class="text-xl space-y-8 max-w-5xl mx-auto">

<v-clicks>

```go
type Logger interface {
    Emit(ctx context.Context, r Record)
}
```

<div class="p-4 bg-gray-800 rounded-lg border-l-4 border-blue">
  <div class="font-bold text-blue mb-2">🎯 Simple and familiar</div>
  <div class="text-gray-300">Similar to other OpenTelemetry APIs and Go logging patterns</div>
</div>

<div class="p-4 bg-gray-800 rounded-lg border-l-4 border-green">
  <div class="font-bold text-green mb-2">📦 All-in-one Record</div>
  <div class="text-gray-300">Single parameter carries all log data - easy to extend, efficient to pass</div>
</div>

</v-clicks>

</div>

<!--
Let me show you the signature we settled on for Logger.Emit.

[click] The method signature is intentionally simple and familiar. It takes a context and a Record, just like many other Go APIs you've seen. This follows the pattern established by other OpenTelemetry APIs and feels natural to Go developers.

[click] The all-in-one Record approach has several advantages. It's easy to extend with new fields without breaking the API. It's efficient to pass around - just one parameter instead of a dozen. And it maps cleanly to the OpenTelemetry log data model we saw earlier.

But this simple signature hides a lot of complexity underneath. The real challenge was making Record creation and manipulation as efficient as possible.
-->

---
layout: center
---

# Record API - Inline Attributes Optimization

<div class="text-2xl mt-8 mb-8">
  Inspired by <span class="text-orange">slog</span> for high performance
</div>

<div class="text-xl space-y-6 max-w-5xl mx-auto">

<v-clicks>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  <div class="font-bold text-blue text-xl mb-3">🎯 Inline Attribute Array</div>
  <div class="text-gray-300 text-base space-y-2">
    <div>• <code class="text-orange">front [5]KeyValue</code> - inline array for first 5 attributes</div>
    <div>• Covers <strong>95% of all use-cases</strong> without heap allocation</div>
    <div>• Only allocates <code class="text-green">back []KeyValue</code> slice when needed</div>
  </div>
</div>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  <div class="font-bold text-green text-xl mb-3">🔧 AddAttributes Method</div>
  <div class="text-gray-300 text-base space-y-2">
    <div>• Fills inline array first, then extends to slice</div>
    <div>• <code class="text-orange">WalkAttributes</code> iterates efficiently over both</div>
    <div>• Zero heap allocations for typical log records</div>
  </div>
</div>

</v-clicks>

</div>

<!--
The Record API uses a clever inline attributes optimization inspired by slog's design.

[click] The key insight is an inline array that holds the first 5 attributes directly in the Record struct. This covers 95% of all logging use-cases without any heap allocation. Only when you have more than 5 attributes does it allocate a separate slice.

[click] The AddAttributes method fills the inline array first, then extends to the slice when needed. WalkAttributes efficiently iterates over both the inline array and the slice. For typical log records with just a few attributes, this means zero heap allocations.

This design achieves the critical goal: calls to Emit on the hot path are extremely fast because most Records never trigger a heap allocation.
-->

---
layout: center
---

# Getting There Was Not Easy

<div class="text-xl space-y-6 max-w-5xl mx-auto">

<div class="grid grid-cols-2 gap-6 text-base">

<div class="space-y-3">
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Record as interface</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Options as parameter</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Record as pointer</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Logger.WithAttributes</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Record attributes as slice</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Use any instead of Value</div>
</div>

<div class="space-y-3">
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Severity encapsulating number+text</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Reuse attribute package</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Mix receiver types for Record</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Add helper methods to Logger</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Rename KeyValue to Attr</div>
  <div v-click class="p-3 bg-red-900/30 rounded border-l-4 border-red">Reuse slog types</div>
</div>

</div>

<div v-click class="text-center mt-8 p-4 bg-gray-800 rounded-lg border-l-4 border-yellow">
  <div class="font-bold text-yellow">⚖️ Each rejected for performance, safety, or API consistency reasons</div>
</div>

</div>

<!--
Getting to our current design wasn't straightforward. We evaluated many different approaches and rejected them for various reasons. Let me walk through each of the 12 rejected alternatives:

[click] Record as interface - We considered making Record an interface, but structs are more performant for value objects. Interfaces hurt performance due to indirect calls being less optimized.

[click] Options as parameter - We tried passing options as parameters, but variadic arguments are always heap allocated, which conflicted with our zero-allocation goals.

[click] Record as pointer - We explored using pointers for records, but passing by value is safer (reduces nil panics), follows slog's design, and can avoid heap allocations.

[click] Logger.WithAttributes - We thought about adding WithAttributes to Logger, but variadic slices are always heap allocated and this approach wouldn't be specification compliant.

[click] Record attributes as slice - We tried using attribute slices, but this requires sync.Pool complexity to avoid allocations and is prone to use-after-free bugs when users retain references.

[click] Use any instead of Value - We considered using Go's any type instead of our Value type, but Go's any doesn't match the OpenTelemetry specification's any type, and using interfaces hurts performance.

[click] Severity encapsulating number+text - We explored combining severity number and text into one type, but the spec defines them as separate fields, and having getters/setters for combined values creates unpleasant UX.

[click] Reuse attribute package - We looked at reusing the existing attribute package, but log attributes have different semantics than common attributes - they're not the same concept.

[click] Mix receiver types for Record - We tried mixing receiver types like slog does, but our benchmarks showed no performance benefit and it violates Go style guidelines that recommend consistency.

[click] Add helper methods to Logger - We considered adding convenience methods to Logger (like Info, Error, etc.), but that would break specification compliance since the spec only defines Emit.

[click] Rename KeyValue to Attr - We debated renaming KeyValue to Attr for clarity, but KeyValue is used for multiple semantics (attributes, map items, body values), not just attributes.

[click] Reuse slog types - We looked at reusing slog types directly, but we need to evolve independently from slog and maintain specification compliance.

[click] Every single alternative was rejected for concrete reasons - usually performance, memory safety, or API consistency concerns. This shows how much thought went into getting the design right.
-->

---
layout: center
class: text-center
---

# Evolution Continues

<div class="text-xl space-y-3 max-w-5xl mx-auto">

<v-clicks>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-blue">
  <div class="font-bold text-blue text-xl mb-3">🔄 Specification Changes</div>
  <div class="text-gray-300 text-base space-y-2">
    <div>• Ongoing work to add complex values to attributes in <strong>all signals</strong></div>
  </div>
</div>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-green">
  <div class="font-bold text-green text-xl mb-3">🎯 Reuse attribute package</div>
  <div class="text-gray-300 text-base space-y-2">
    <div>• Would allow reusing <code class="text-orange">attribute</code> package instead of <code class="text-blue">log.KeyValue</code></div>
    <div>• Could simplify cross-signal attribute sharing</div>
  </div>
</div>

</v-clicks>

</div>

<!--
The design story doesn't end here. Our work continues as the OpenTelemetry specification itself evolves.

[click] The OpenTelemetry specification is a living document that continues to evolve. New features and improvements are being added regularly. Our Go implementation must adapt to these changes.
One particularly interesting ongoing change is the work to add complex values to attributes across all OpenTelemetry signals - traces, metrics, and logs. Currently, only logs support complex attribute values. 

[click] If this change goes through, we could potentlly reuse the existing attribute package instead of our specialized log.KeyValue types. This would simplify cross-signal attribute sharing and reduce the overall API surface.

The key lesson here is that good API design isn't just about getting it right once - it's about building something that can evolve gracefully as requirements change. Our methodical approach to design decisions, comprehensive documentation, and performance validation gives us the foundation to adapt to future specification changes while maintaining the performance and user experience that makes the API valuable.
-->

---
layout: center
class: text-center
---

# TL;DR


<div class="text-xl space-y-3 max-w-5xl mx-auto">

<v-clicks>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-blue">
  <div class="font-bold text-blue text-xl mb-3">🎯 Clear Priorities Matter</div>
  <div class="text-gray-300 text-base">
    Define constraints and requirements with priorities.
  </div>
</div>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-green">
  <div class="font-bold text-green text-xl mb-3">🔬 Test, Don't Trust</div>
  <div class="text-gray-300 text-base">
    Every design decision validated with tests and benchmarks.
  </div>
</div>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-orange">
  <div class="font-bold text-orange text-xl mb-3">📋 Document Everything</div>
  <div class="text-gray-300 text-base">
    Comprehensive design docs prevent going in circles and help with evolution.
  </div>
</div>

<div class="p-3 bg-gray-800 rounded-lg border-l-4 border-yellow">
  <div class="font-bold text-yellow text-xl mb-3">🔄 Design for Evolution</div>
  <div class="text-gray-300 text-base">
    APIs must evolve gracefully as requirements change.
  </div>
</div>

</v-clicks>

</div>

<!--
Here are the key takeaways from our OpenTelemetry Go Logs API design journey:

[click] Clear priorities matter. We defined our constraints with explicit priorities: specification compliance first, performance second, user-friendliness third. This framework guided every single decision we made.

[click] Test, don't trust. Every design decision was validated with actual benchmarks. We used benchstat extensively to compare approaches and ensure our assumptions were correct. If we thought something would be faster, we proved it with data.

[click] Document everything. Our comprehensive design document wasn't just documentation - it was a practical tool that prevented us from going in circles and provides the foundation for future evolution.

[click] Design for evolution, not perfection. APIs must evolve gracefully as specifications change. Our methodical approach created foundations that can adapt to future requirements while maintaining performance and user experience.

The most important lesson: good API design is a process, not a destination. It requires discipline, measurement, and the humility to test your assumptions against reality.
-->

---
layout: center
---

# Extras

<div class="text-xl space-y-6 max-w-5xl mx-auto">

<v-clicks>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-blue">
  <div class="text-gray-300 text-base">
    <a href="https://www.youtube.com/watch?v=ZMZpH4yT7M0" class="text-blue hover:underline">🧠 Understanding Allocations: the Stack and the Heap</a> by Jacob Walker - describes escape analysis in detail
  </div>
</div>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-green">
  <div class="text-gray-300 text-base">
    <a href="https://www.youtube.com/watch?v=tC4Jt3i62ns" class="text-green hover:underline">📊 A Fast Structured Logging Package</a> by Jonathan Amsterdam - GopherCon Europe 2023
  </div>
</div>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-orange">
  <div class="text-gray-300 text-base">
    <a href="https://goperf.dev/01-common-patterns/" class="text-orange hover:underline">⚡ Common Go Patterns for Performance</a> - practical optimization techniques
  </div>
</div>

<div class="p-6 bg-gray-800 rounded-lg border-l-4 border-purple">
  <div class="text-gray-300 text-base space-y-2">
    <div><a href="https://go.dev/doc/diagnostics" class="text-purple hover:underline">🔧 Go Diagnostics</a> - profiling and debugging tools</div>
    <div><a href="https://go.dev/doc/gc-guide" class="text-purple hover:underline">🗑️ Go GC Guide</a> - garbage collector tuning and understanding</div>
  </div>
</div>

</v-clicks>

</div>

<!--
These resources were instrumental in helping me understand the technical foundations needed for high-performance Go API design:

[click] Jacob Walker's presentation on memory management helped me understand when and why allocations happen, which was crucial for achieving zero-allocation goals.

[click] Jonathan Amsterdam's talk about slog design provided invaluable insights into structured logging performance patterns that we adapted for OpenTelemetry.

[click] The Go performance patterns guide gave practical techniques for optimization that we applied throughout our design process.

[click] The official Go documentation on diagnostics and garbage collection helped us understand how to measure and optimize our implementation effectively.

These resources formed the technical foundation that enabled our evidence-based design approach.
-->

---
layout: center
class: text-center
---

# Questions?

<div class="text-6xl mb-8">🙋‍♀️🙋‍♂️</div>

<!--
I apparently spend too much time talking.
Time for questions!
-->

---
layout: center
---

# Thank You!

This presentation: <https://pellared.github.io/otel-go-logs-design-talk>

<div class="text-lg mx-auto space-y-2">

<span v-click class="text-2xl">Special thanks 🙏</span>

<v-clicks>

- Liudmila Molkova, Trask Stalnaker, Ted Young, Austin Parker
- Tyler Yahn, Cijo Thomas, Jonathan Amsterdam
- OpenTelemetry Go and Specification SIG
- Everyone who asked questions
- GenAI (sic!)

</v-clicks>
</div>

<div v-click>
<div class="mt-8 text-xl text-red">
  Don't let your logs be trash 🗑️
</div>
<div class="text-2xl mb-2 text-green">
  May your logs be structured! 🎉
</div>
<div class="flex text-2xl gap-2">
  <img src="./opentelemetry-logo-nav.png" alt="OpenTelemetry" class="h-8" />
  <strong>
    <span class="text-orange">Open</span>
    <span class="text-blue">Telemetry</span>
  </strong>
  ❤️
</div>
</div>

<br>

<div v-click class="text-xl">

**GitHub**: [@pellared](https://github.com/pellared)

[**CNCF Slack**](https://slack.cncf.io/): Robert Pajak
</div>

<!--

Thank you all for listening.
I hope you learned something useful today.

[click] Special credits to

[click] People who continuously help with all the logs work

[click] Those who helped me a lot during implementation of logs in OTel Go 

[click] OTel contributors for reviewing my pull requests and providing a lot of comments

[click] Thank you for all those that asked questions.

[click] GenAI and Copilot that helped me a lot in preparing the presentation in 4 hours.

[click] Now go forth and log responsibly!

[click] Find me on GitHub as pellared or CNCF Slack as Robert Pajak.

-->


