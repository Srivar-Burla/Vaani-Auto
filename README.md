# Vaani Auto

**An offline-first, hybrid edge-cloud voice assistant for the vehicle cockpit: product and architecture design.**

👉 **[Read the design doc](https://srivar-burla.github.io/Vaani-Auto/)**

Vaani Auto lets the driver and passengers talk to the car naturally, in any of 22 Indian languages including mixed-language speech, and have the car respond by voice and by action: adjusting the cabin, navigating, placing calls and reading messages, answering questions about the vehicle and the world, and narrating what the safety systems are seeing.

This repository holds the design document, a single self-contained page published with GitHub Pages. It is a product and systems design exercise, not shipping code.

## Design targets

| | |
| --- | --- |
| **~90%** | of interactions handled fully on the car's own chip, no network needed |
| **~1 s** | voice-to-voice response on the on-device path |
| **22** | Indian languages, mixed-language speech included |
| **0** | write paths into the safety-critical (ASIL-D) domain |

## What the doc covers

1. **The product**: who it's for and what it deliberately is not (it never touches steering, braking or any safety-rated function).
2. **Design principles**: offline-first, LLM outside the safety loop, privacy by default, deterministic execution.
3. **Architecture and routing**: an on-device pipeline (speech recognition, translation, intent classification and a policy router) that sends commands to a deterministic executor and questions to an on-device LLM, with the cloud used only as overflow.
4. **On-device retrieval (RAG)** for questions about the vehicle itself.
5. **Feature catalog**, from cabin control to spoken safety alerts.
6. **Safety, privacy and trust**: a one-way, read-only safety feed and in-car data handling that suits India's DPDP rules.
7. **Latency budget** for each stage.
8. **Decisions and reasoning**, with the trade-offs behind each one.

Related: [Vaani Mk1](https://github.com/Srivar-Burla/Vaani-Mk1), the working multilingual voice assistant this design grows out of.
