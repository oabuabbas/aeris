<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="AERIS, a gas warning that looks ahead. Graduation project, Jadara University"></picture>

AERIS is a home safety prototype for gas, smoke and fire. An ordinary alarm waits until the gas reaches a limit. AERIS follows the trend of the readings, so it can warn earlier and explain why in Arabic and English.

**[Try the demo in your browser](https://oabuabbas.github.io/aeris/)**

<a href="https://oabuabbas.github.io/aeris/"><img src="demo/preview.webp" width="100%" alt="Animated demo: gas rises in a kitchen, the AERIS-style warning appears first and the ordinary alarm speaks about half a minute later"></a>

*A small simulation written for the page, running faster than real time. It does not contain the project's model, code or data.*

## Real tests

<a href="https://oabuabbas.github.io/aeris/"><img src="demo/real-test.webp" width="100%" alt="The scale model during a gas test: an amber light on the device and a warning on the screen"></a>

Two separate tests on the scale model. When gas reaches the sensor, the state moves from green to warning. With a flame, it turns red and the fan starts. [Watch the recording](https://oabuabbas.github.io/aeris/) (21 seconds, no sound).

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.svg"><img src="assets/how-it-works-light.svg" width="100%" alt="Four steps: sense, predict, explain, act. If the network is down, the device still raises the alarm by itself."></picture>

- **It follows the trend.** The warning depends on how fast the readings rise, not only on the limit.
- **It explains itself.** The app says what is happening and what to do, in Arabic or English.
- **It has a local fallback.** If the network is down, the device still raises the alarm by itself.

<img src="assets/console.webp" width="100%" alt="AERIS web console showing a danger alert, six readings and a chat in English and Arabic">

*The web console, running with simulated readings.*

## What is real and what is not yet

| Part | Status |
|---|---|
| Gas and smoke sensor, flame sensor | Read live on the prototype (an MQ-2 and a flame sensor on an ESP32-S3) |
| Carbon monoxide, natural gas and air quality | In the design, not active yet. Their readings are simulated |
| Forecast model | Trained on generated data so far, so it is not proven on real leaks |
| Explanations in Arabic and English | Working, with fixed wording |
| Tests | On the scale model only. Not in a real home yet |

AERIS is a student prototype and not a certified safety device.

## My part

I led the four-member team and worked on the backend and the IoT integration. The project reached the on-site finals of the 13th National Technology Parade in Jordan in 2026.

[Case study on my portfolio](https://portfolio-omar-abuabbass.vercel.app/case-studies/aeris)

## Source code

The code, the trained model and the data are private. This page shows what the project does. For a walkthrough, contact me through [my GitHub profile](https://github.com/oabuabbas).
