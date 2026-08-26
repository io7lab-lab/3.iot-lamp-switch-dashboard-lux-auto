# io7 IoT Lamp with Switch and Lux Sensor with Automation Control

The finished Chapter 3 system: lamp, button, and lux sensor dummies plus a dashboard. A `Lux` function node turns `lamp1` on below 800 lux and off above it, and a gate node on that automation path — driven by an `Auto` ui-switch through a `control` topic — lets you disable the automation while manual control still works.

Import `flows.json`, install `@flowfuse/node-red-dashboard` and `node-red-contrib-simple-gate`, then run the three dummies: `npx github:io7lab/io7dummy-device lamp` / `button` / `lux` (arrow keys in the lux terminal switch between the ~200 and ~900 lux ranges).

See Chapter 3, Sections 3.4.4 and 3.4.5 of the book.

<img width="800" height="474" alt="UHFRTO5JCP5XE" src="https://github.com/user-attachments/assets/f65f12f9-a708-48a8-98e3-aa889b28aa8c" />
