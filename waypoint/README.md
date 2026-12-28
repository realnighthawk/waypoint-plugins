# Nighthawk Waypoint

Let your agent use the devices you own: your Mac, your iPhone, your server and your Raspberry Pi. You choose what is allowed on each device, and nothing
is until you do.

## What is in it

- **A connection** to the hosted Waypoint at `https://api.nighthawklabs.org/mcp`.
- **A skill** that tells the agent how to use your devices well: ask once, look before changing something, and never say that a thing was sent when it
  waits for your tap.

It runs no code on your computer: there are no hooks, scripts or packages in it.

## Before you start

You need a Waypoint account ([ask for one](https://accounts.nighthawklabs.org/waitlist)) and a device in it: the
[Mac app](https://waypoint.nighthawklabs.org), for example. Then sign in: in Claude Code, type `/mcp`. Your agent signs in through the browser, and the plugin keeps no password or token.

## What it can do

The tools are the ones you allow on your devices, so they differ from person to person. They can read things and change them:

- **On a Mac:** calendar, reminders, notes, shortcuts, Chrome, and the apps you add; its camera, screen, microphone and speaker.
- **On an iPhone:** places and travel times, location, calendar, reminders, contacts, alarms. Directions, messages, emails, calls and music are only
  prepared, and you start them with a tap. While Waypoint is open, its cameras, microphone, speaker and screen.
- **On a server or a Raspberry Pi:** the MCP servers you connect there.

What a tool returns goes through Waypoint to your agent. An agent that wants to keep watching, listening or reporting asks you first, on that device,
and it shows there while it runs. Each device keeps its own log of every use, and has a switch that stops them all.

## Try it

- What is on my calendar today?
- Remind me to call the bank on Monday at 10.
- Start directions to the airport on my phone.

## Privacy and support

[Privacy](https://waypoint.nighthawklabs.org/privacy.html), [terms](https://waypoint.nighthawklabs.org/terms.html) and
[support](https://waypoint.nighthawklabs.org/support.html).

## License

Apache License 2.0.
