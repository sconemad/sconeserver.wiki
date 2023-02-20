This shows the bare minimum code required to implement a SconeServer module. Its not intended to be particularly useful, but could be used as a template for other simple modules.

The module is called "tuesdayonly", and its purpose is to only allow connections on tuesdays! It doesn't do any actual communications - it just decides whether a connection should be accepted or not by returning either true or false from the Module::connect() method.

Being very simple, this module can be implemented in a single source file. Anything more complicated than this would generally be better split into separate source files and headers.

```C++
// ../examples/tuesdayonly/TuesdayOnly.cpp
/* SconeServer example

A very simple module which only allows connections on Tuesdays!

Copyright (c) 2000-2006 Andrew Wedgbury  */

#include "sconex/Module.h"
#include "sconex/ModuleInterface.h"
#include "sconex/Date.h"

//=============================================================================
// Our module class, which must be derived from scx::Module
class TuesdayOnlyModule : public scx::Module {

public:

  TuesdayOnlyModule();
  
  virtual ~TuesdayOnlyModule();

  virtual std::string info() const;
  
  virtual int init();

  virtual bool connect(
    scx::Descriptor* endpoint,
    scx::ArgList* args
  );

};

// The following must be present to allow the resulting
// shared object to be used as a SconeServer module.
SCONESERVER_MODULE(TuesdayOnlyModule);

//=============================================================================
// Constructor
TuesdayOnlyModule::TuesdayOnlyModule()
  : scx::Module("tuesdayonly", scx::VersionTag(1,0,0))
{
  // Specify module name and version in base constructor
}

//=============================================================================
// Destructor
TuesdayOnlyModule::~TuesdayOnlyModule()
{
  // Nothing to do here
}

//=============================================================================
// Return an information string describing this module
std::string TuesdayOnlyModule::info() const
{
  return "Copyright (c) 2000-2005 Andrew Wedgbury\n"
  "A very simple example module which only allows connections on Tuesdays!\n";
}
  
//=============================================================================
// Initialise the module
int TuesdayOnlyModule::init()
{
  // Everything is fine so return 0
  return 0;
}

//=============================================================================
// Notification of connection attempt
bool TuesdayOnlyModule::connect(
  scx::Descriptor* /* endpoint */,
  scx::ArgList* /* args */
)
{
  // Return 'true' only if today is a tuesday, otherwise return 'false' -
  // causing the connection to be dropped.
  return (scx::Date::now().day() == scx::Date::Tue);
}
```

Note that the SCONESERVER_MODULE declaration **must** be present in order to allow the resulting shared object to be used as a SconeServer module. It should be declared **once** - preferably in the source file containing the module class. This is because it expands to implement a standard entry point, which constructs and returns an instance of the module class.

## Building the module

This should be fairly straightforward provided SconeServer has been installed, basically you need to link with libsconex, producing a shared object or dynamic link library. For example, using gcc, this can be done with:

```
$ g++ -shared -lsconex -o tuesdayonly.so TuesdayOnly.cpp
```

## Loading into SconeServer

The module binary should be named "tuesdayonly.so". This should be copied to SconeServer's module directory (mod_path). The module can then be loaded with the SconeScript command:

```
insmod("tuesdayonly")
```

Add this to "sconeserver.conf" if you want the module to be loaded every time SconeServer starts.

## Using the module

The module can be used to control access to any module(s) following it in its route chain. Assuming the module has been built and loaded into SconeServer (see above), if we set up a route chain like this (either in sconeserver.conf, or from a configuration console):

```
router.add("tuesweb");
 router.tuesweb.add("tuesdayonly");
 router.tuesweb.add("http");
```

Then our module "tuesdayonly" will act as a filter on the "tuesweb" route chain - only allowing connections to pass through to the "http" module (which could be, for example, a web server) on tuesdays.