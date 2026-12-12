# Gordan Grgić

My background is in industrial electronics, quality control,
calibration and fault analysis. Based in Brussels, I develop
practical projects that connect hardware, software and everyday needs.

I'm interested in technical work involving testing, diagnostics
and system integration.

[Explore my portfolio](https://gordangrgic.com/)

## grgaGrow — From soil measurements to useful information

<img src="images/grgagrow-enclosure.webp" width="760" alt="grgaGrow controller enclosure: 12 V supply, ESP32-S3 RS485 board, vent and SHT31 sensor">

<img src="images/grgagrow-probe.webp" width="380" alt="RS485 soil probe being installed in the lawn">

<sub>The controller enclosure I built and wired, with its vent and SHT31 sensor · a probe going into the lawn</sub>

A soil-monitoring and garden-management project: two RS485 soil
probes in my lawn, an ESP32-S3 controller and a cloud application.

The application brings together measurement history, weather,
garden records and alerts, with separate public views and a private
owner workspace.

My contribution includes defining the garden workflow, deciding
how readings and uncertainty should be presented, building and wiring
the hardware, and checking software and firmware behaviour.

One important design rule: an old reading must not look like a
current measurement. Missing or unreliable data should remain
visible and should not support a watering recommendation.

**Status** (checked 12 December 2026): Both probes have been in
the lawn since 24 November 2026 and report soil moisture and
temperature over Wi-Fi every 10 minutes. The readings are public on a
live page. They are not yet validated: moisture is uncalibrated and
pH is treated as unreliable until it can be checked against a soil
test kit.

[Project notes, application and hardware plan](https://gordangrgic.com/projects/grgagrow/)

## MILA* — A personal audio streamer

<img src="images/mila-hardware.jpg" width="480" alt="MILA streamer setup with touch screen, DAC, linear power supply and active monitors">

<sub>The original Raspberry Pi 5 setup with touch screen, DAC and linear power supply</sub>

A personal audio streamer shaped around my music library and
listening habits. It started on a Raspberry Pi 5; since December 2026
it runs on a fanless mini PC with a USB DAC.

I define the requirements and interface behaviour, evaluate changes
on the device and document problems found during use.

**Status** (checked 12 December 2026): In daily use, under development.

[Explore MILA*](https://gordangrgic.com/projects/mila/)

## Our Laundry — Check before carrying the laundry downstairs

<img src="images/our-laundry-illustration.webp" width="420" alt="Illustration: checking the laundry status on a phone">

<sub>Illustration from the project page</sub>

A shared-laundry project exploring how residents can understand
machine status before visiting the laundry room.

My focus is defining meaningful states: a running machine, a finished
cycle and collected laundry are different facts.

**Status:** Home prototype: two electricity meters monitor one washer
and one dryer, with a private web app for residents. The public demo
uses simulated machines. A shared-laundry pilot is the next step.

[Explore Our Laundry](https://gordangrgic.com/projects/our-laundry/)

## My contribution and use of AI

I define the problems and requirements, guide implementation decisions,
and use testing and documented findings to evaluate the results.

AI coding assistants generate a substantial part of the code.
My contribution centres on practical technical knowledge, project
direction, troubleshooting and verification.

I distinguish simulated demonstrations, software checks and behaviour
verified on physical hardware.

