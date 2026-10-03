# midea-ac

Control Midea air conditioners from Java over your local network. No cloud at runtime, no dependencies, Java 17+.

Midea builds the indoor units and Wi-Fi modules for many brands, so this also works for units sold under other names. If your unit is set up through the **MSmartHome**, **NetHome Plus** or **Midea Air** app, it is probably supported.

The protocol code is a port of [midea-local](https://github.com/midea-lan/midea-local) 12.1.0, the library behind Home Assistant's `midea` integration. Only the air conditioner part (device type `0xAC`) was ported.

```java
try (MideaAirConditioner ac = new MideaAirConditioner(cfg)) {
    AcState s = ac.refresh();
    System.out.println(s.getIndoorTemperature() + " C");

    ac.control().mode(OperatingMode.COOL).targetTemperature(23).send();
}
```

## Where to start

New here? Go through these in order:

1. [Installation](Installation): add the library to your project
2. [Finding your unit and token](Finding-Your-Unit-and-Token): the one-time setup
3. [Connecting](Connecting): configure the client
4. [Reading status](Reading-Status) and [Controlling the unit](Controlling-the-Unit)

## Reference

- [Extra features](Extra-Features): breezeless, louvers, self cleaning and more
- [Capabilities](Capabilities): find out what a unit supports
- [Listeners and polling](Listeners-and-Polling): keep the state current in the background
- [Error handling](Error-Handling)
- [Command line tool](Command-Line-Tool)
- [How it behaves](How-It-Behaves): timing, threads, optimistic state
- [Protocol overview](Protocol-Overview): what goes over the wire
- [Troubleshooting](Troubleshooting)

## Links

- Source: [github.com/LinzN/midea-ac](https://github.com/LinzN/midea-ac)
- Builds: [builds.mirranet.de/job/midea-ac](https://builds.mirranet.de/job/midea-ac/)
- License: MIT
