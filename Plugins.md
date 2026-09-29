# Plugins

*For: people who write C#.*

A plugin is a DLL that adds commands and features. Plugins are off by default: put the DLL in the `plugins` folder
next to `nocatFarm.exe`, turn on **Load plugins** (Settings → Global settings → Updates & plugins, under Show advanced, or
`set PluginsEnabled true`), and restart. `plugins` and the dashboard's Plugins page list what's loaded and the
commands they added; each plugin has its own on/off switch there.

A plugin runs inside nocat.farm, next to your Steam logins. **Only run plugins you wrote or fully trust.**

**→ [How to write one](https://github.com/VisaHolder/nocatfarm/blob/main/PLUGINS.md)** - a working plugin in five minutes.

ArchiSteamFarm plugins don't work in nocat.farm; [PLUGINS.md](https://github.com/VisaHolder/nocatfarm/blob/main/PLUGINS.md#not-supported-asf-plugins) explains why.
