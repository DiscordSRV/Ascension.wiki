# Ascension Developer Guide


## The main class

The main class structure, from top to bottom
 - `DiscordSRVApi` (interface)
   + In the `:api` module
   + Exposes limited methods for API users (using API types)
  
 - `DiscordSRV` (interface)
   + In the `:common` module
   + "Upgrades" some of the methods in `DiscordSRVApi` to implementation types (eg. `IProfileManager` -> `ProfileManagerImpl`)
   + Exposes internal methods that aren't platform dependent
   + Nearly everything is accessible from here, `logger()`, `config()`, `jda()`, `httpClient()`, `placeholderService()` etc.
   + The primary type that is passed to (almost) everything via [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection)
     - Avoids the nasty generics of `AbstractDiscordSRV`
  
 - `AbstractDiscordSRV<C, CC>` (abstract class)
   + In the `:common` module
   + C and CC are the configuration types which will be specified by the **Platform**DiscordSRV class
   + Implements `DiscordSRV` and `DiscordSRVApi` methods which don't rely on platform code
   + The 'true' main class of DiscordSRV
  
 - `ServerDiscordSRV<C, CC>` and `ProxyDiscordSRV<C, CC>` (abstract classes)
   + In the `:common` module
   + Contains server or proxy specific code
     - for example: server switch messages are only required on the proxy so registering them happens in ProxyDiscordSRV
  
 - **Platform**DiscordSRV (`BukkitDiscordSRV`, `BungeeDiscordSRV` etc.) (regular classes)
   + In the platform's module (`:bukkit`, `:bungee` etc.)
   + The platform implementation
   + Dependency injected into plugin hooks and platform specific implementations
  
Illustration of the above:  
![](https://i.imgur.com/MvZYoHv.png#)

## JarInJar loading

Very similar to LuckPerms. Required to **safely** load dependencies at runtime on platforms that don't expose their classloader (Velocity & Fabric do for example)

The `:platform:loader` is the file that is installed on the server and it contains the `.jarinjar` (avoids shadow behavior of flattening `jar`s) for the `:platform` code.

The `:platform:loader` contains the `:api` module (including it's dependencies), as code from `:platform` and dependencies loaded at runtime cannot be accessed by other plugins, as well as the bare minimum of code to launch the `:platform` code.

Illustration of the above  
![](https://i.imgur.com/cIRcDFb.png)

## Logging

In order to deal with dependencies which use Slf4j, DiscordSRV has it's own implementation of it that is relocated to `com.discordsrv.dependencies.org.slf4j`(`.impl`) which redirects log messages to DiscordSRV's own logger as shown in the below illustration.

DiscordSRV's own logging happens through `DiscordSRV#logger` and `Module`s and other types should use the `NamedLogger` proxy to specify the name of the component the log messages are for. This is the replacement for the `Debug` categories in DiscordSRV1.

All log messages flow through `DiscordSRVLogger`, which...
 - Filters & cleans up log messages (from dependencies)
 - Stores them as log files for debugging
   + Keeps 3 files, rolling over when DiscordSRV is initialized
 - And forwards them to the platform's logger

Illustration of the above  
![](https://i.imgur.com/l7QrB2H.png)