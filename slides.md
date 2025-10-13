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

🔧 Logging

⚡  Designing Logs API

</v-clicks>

</div>

<!--
This talk is going to cover the following topics:

[click] what is OpenTelemetry,

[click] how you can emit logs and why we need an OpenTelemetry Logs API,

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


