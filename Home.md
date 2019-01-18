# Communication

There's no concept of Sentinels (read below) on Membrane yet, so for the Android App, we need a way to emulate this functionality with endpoints:

 1. `user`: queries the Android driver `{ batteryLevel wifiSsid }`
 2. `driver`: sends a push-notification to the Android app to wake it up. The notification includes the endpoint URL of the program
 4. `app`: is woken up by the OS and connects to the URL, basically asking "what do you need from me?"
 5. `driver`: responds with "The battery level and the current wifi name, please"
 6. `app`: reads the data and sends it to the same endpoint
 7. `driver`: resolves the query using this data

Once we've implemented Sentinels, there will be standard Android/iOS/node.js libraries and Membrane functions to standardize this communication and create a promise-based request/response model

## Sentinels

Membrane will soon have the concept of Sentinels: programs that live outside Membrane (on your phone, for example) but are part of a Membrane program. Sentinels are external components to a Membrane program.

When you run the sentinel (on your phone, computer, external server), you have to "pair it" to its corresponding Membrane program, this establishes a two-way, encrypted communication channel. This channel can be used, for example, to request data that a Membrane program couldn't get otherwise (e.g. the battery level of your phone). **Sentinels are needed to access data that doesn't have an API reachable over the internet**. Some example sentinels:

 - The Android driver will use a sentinel Android App to query data from the phone and control it remotely (same for other operating systems, such as iOS, Windows, Linux, MacOS, etc)
 - Smart light bulbs (such as Phillips Hue), normally have a LAN-only API. The Hue driver will have a sentinel program (probably node.js) running on a computer at home so that the Membrane program can access the light bulbs
 - A "Browser" driver that can access/control a Web browser (e.g. Chrome). In this case the sentinel program could be a Chrome Extension.
