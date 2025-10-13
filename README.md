# A tale of designing OpenTelemetry Go Logs

This talk covers the methodical process used to design a high-performance, specification-compliant logging API for OpenTelemetry Go.
It explores the complete journey from initial prototypes to production-ready implementation, highlighting key challenges like achieving zero allocations on the hot path, balancing user-friendliness with performance, and designing APIs that evolve gracefully as specifications change.
The presentation demonstrates an evidence-based approach where every design decision was validated with benchmarks, resulting in many rejected alternatives and comprehensive documentation of the final design.
