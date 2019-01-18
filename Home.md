# Communication
## Sentinels

Membrane will soon have the concept of Sentinels: programs that live outside Membrane (on your phone, for example) but are part of a Membrane program.

When you run the sentinel program (on your phone, computer, external server), you have to "pair it" to its corresponding Membrane program, this establishes a two-way, encrypted communication channel. This channel can be used by the program to request data that it couldn't get otherwise (e.g. the battery level of your phone). Some example sentinels:

 - The Android app that runs on your phone. The Android driver will use its sentinel App to query data from the phone and also control it remotely if needed (same for other operating systems, such as iOS, Windows, Linux, MacOS, etc)
 - Smart light bulbs (such as Hue), normally have a LAN only API. These drivers will have a sentinel program running on a computer at home so that the Membrane program has access to the light bulbs
 - A "Browser" driver is a driver that can be used to access/control a Web browser. In this case the sentinel program could be a Chrome Extension.

## Android

There's no concept of Sentinels on Membrane yet, so we need a way to emulate this functionality with endpoints:

 1. `user`: sends a query to the driver for the battery level
 2. `driver`: sends a push-notification to the Android app. The notification includes the endpoint URL of the program
 4. `app` connects to the URL asking "what do you need from me"
 5. `driver`: responds with "The battery level please"
 6. `app`: reads the battery level and sends it to the endpoint
 7. `driver`: resolves the query this data

Once we've implemented Sentinels, there will be an Android library to facilitate this communication, and functions the driver can use to communicate with its sentinels in a standardized way.
