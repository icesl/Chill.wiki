# IceSL Plugin System

This is the official documentation of the IceSL plugin system. In here you will find general information of the plugin system, how to set up a framework to create a plugin and the technical specification of the interface to IceSL. Additionally, a small guide on how to create a plugin together with a break-down of the examples packaged in the source code are also featured here.

1. [The Plugin System](#general)

2. [Setting Up the Framework](#framework)

3. [Interface Specification](#specification)
   1. [Settings Interface](#settings)
   2. [Infill Plugin](#infill)
   3. [Post-processing contours Plugin](#post-processing-contours)
   4. [Post-processing Plugin](#post-processing)
   5. [Machine Code Plugin](#machinecode)
   6. [Interface Structures](#structures)

4. [Creating Your Own Plugin](#creating)
   1. [The Shared Library Interface](#sharedlibrary)
   2. [Plugin Examples](#examples)

## The Plugin System <a name="general"></a>

The plugin system allows for user-defined behavior to be executed on some of the stages of the IceSL pipeline:

![pipeline](https://github.com/shapeforge/Chill/blob/d1ae5cdf650952b63798f2b6651b10eceb598072/images/plugin_system_pipeline.png)

An IceSL plugin is a shared library file (`.dll` on Windows platforms and `.so` on Linux OS's). This file should be placed in the folder `icesl-plugins` which is contained in the IceSL's installation directory. The option *Use plugins* should be activated in IceSL.

![use_plugins](uploads/73413f12ee27399d5bcd6bd072a6d9dc/image.png)

Plugin files are automatically picked up by IceSL at startup. They, however, could be ignored for the following two reasons:

1. Missing or incorrect shared interface functions.
2. Interface version mismatch.

To check what version of the plugin system was compiled with a particular build of IceSL, call the lua function `plugin_system_version`:

![image](uploads/b649e4d75a7567bd4b231e8b3a9e62aa/image.png)

Make sure you're using the latest interface as well as the latest version of IceSL.


```c++
namespace IceSLInterface
{
class IPlugin
{
public:
  IPlugin() = default;
  virtual ~IPlugin() = default;

  // Initializes all resources (e.g., hardware handles, file assets, ports, etc) the plugin will use.
  // Returns `true` if successful
  virtual bool initialize(
    // `env` encapsulates the environment variables on which IceSL operates.
    // The class `IPluginEnvironment` is subject to change as the environment of IceSL changes.
    IPluginEnvironment &env 
  ) = 0;

  // Disposes of the resources used by the plugin.
  virtual void dispose() = 0;

  // Adds printing settings specific to the plugin to IceSL's settings panel.
  virtual bool addPluginSettings(
    // 'enumarable_settings' controls the printing settings of IceSL.
    // The `EnumerableSettingsInterface` class is the interface through which the user 
    // can query existing parameters or add new parameters specific to the plugin.
    // It is explained in detail on the next section.
    EnumerableSettingsInterface& enumerable_settings
  ) = 0;

  // Executes UI commands specific to the plugin.
  virtual void gui(
    // 'postService' is `true` whenever IceSL is done slicing the geometry and `false` otherwise.
    bool postService
  ) = 0;

  // These functions provide basic details of the plugin and are used by IceSL for UI purposes.
  virtual std::string name() const = 0;
  virtual std::string author() const = 0;
  virtual std::string comment() const = 0;
};
```
