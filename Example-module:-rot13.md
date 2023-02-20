Here we develop a more complex module, which deploys a stream to perform simple transforms on textual data. This could be used as a template for modules that provide filtering functionality, such as encryption, compression and bandwith limiting.

The module is called "rot13" and its purpose is to transform text using the [rot13](http://en.wikipedia.org/wiki/ROT13) method - commonly used to obscure the answers to puzzles on internet discussion forums. Both ingoing and outgoing channels can be transformed, this is selectable using a pair of options passed from the configuration file.

This time we split the code into source and header files. As well as a module class, we also require another class - a stream, which is deployed by the module from its connect() method. The stream performs the required transforms whenever data is read and written by subsequent streams.

First the module class:
```C++
// ../examples/rot13/Rot13Module.h
/* SconeServer example

Simple rot13 text transform module

Warning: The "encryption" provided by this module should not be considered
secure by any means. Its purpose is to demonstrate the basic principles for
creating modules that modify data streams within the SconeServer framework.

Copyright (c) 2000-2005 Andrew Wedgbury  */

#include "sconex/Module.h"

//=============================================================================
// Our module class, which must be derived from scx::Module
class Rot13Module : public scx::Module {

public:

  Rot13Module();
  
  virtual ~Rot13Module();

  virtual std::string info() const;
  
  virtual int init();

  virtual bool connect(
    scx::Descriptor* endpoint,
    scx::ArgList* args
  );

};
```

```C++
// ../examples/rot13/Rot13Module.cpp
/* SconeServer example

Simple rot13 text transform module

Copyright (c) 2000-2005 Andrew Wedgbury  */

#include "Rot13Module.h"
#include "Rot13Stream.h"

#include "sconex/ModuleInterface.h"

// The following must be present to allow the resulting
// shared object to be used as a SconeServer module.
SCONESERVER_MODULE(Rot13Module);

//=============================================================================
// Constructor
Rot13Module::Rot13Module()
  : scx::Module("rot13", scx::VersionTag(1,0,0))
{
  // Specify module name and version in base constructor
}

//=============================================================================
// Destructor
Rot13Module::~Rot13Module()
{
  // Nothing to do here
}

//=============================================================================
// Return an information string describing this module
std::string Rot13Module::info() const
{
  return "Copyright (c) 2000-2005 Andrew Wedgbury\n"
  "Simple rot13 text transform module\n";
}
  
//=============================================================================
// Initialise the module
int Rot13Module::init()
{
  // Everything is fine so return 0
  return 0;
}

//=============================================================================
// Notification of connection attempt
bool Rot13Module::connect(
  scx::Descriptor* endpoint,
  scx::ArgList* args
)
{
  const scx::ArgInt* a_input =
    dynamic_cast(args->get(0));
  const scx::ArgInt* a_output =
    dynamic_cast(args->get(1));

  if (args->size() != 2 ||
      !a_input ||
      !a_output) {
    log("Invalid options specified");
    return false;
  }
  
  Rot13Stream* s = new Rot13Stream( a_input->get_int(), a_output->get_int() );
  s->add_module_ref(ref());
  
  endpoint->add_stream(s);
  return true;
}
```

Most of this is similar to the previous example. The only interesting bit is the connect() method, where we interpret any arguments that are passed from the configuration settings and add a newly constructed Rot13Stream object to the socket.

Everything else is handled by the Rot13Stream class, which looks like:

```C++
// ../examples/rot13/Rot13Stream.h
/* SconeServer (http://www.sconemad.com)

Simple Rot13 text transform stream

Copyright (c) 2000-2005 Andrew Wedgbury  */

#ifndef rot13Stream_h
#define rot13Stream_h

#include "sconex/Stream.h"

//=========================================================================
class Rot13Stream : public scx::Stream {

public:

  Rot13Stream(
    bool rot_input,
    bool rot_output
  );

  ~Rot13Stream();
  
protected:

  virtual scx::Condition read(void* buffer,int n,int& na);
  virtual scx::Condition write(const void* buffer,int n,int& na);

  char rot13(char c);
  
private:

  bool m_rot_input;
  bool m_rot_output;
  
};

#endif
```

```C++
// ../examples/rot13/Rot13Stream.cpp
/* SconeServer (http://www.sconemad.com)

Simple Rot13 text transform stream

Copyright (c) 2000-2005 Andrew Wedgbury  */

#include "Rot13Stream.h"

//=========================================================================
Rot13Stream::Rot13Stream(
  bool rot_input,
  bool rot_output
)
  : scx::Stream("rot13"),
    m_rot_input(rot_input),
    m_rot_output(rot_output)
{
}

//=========================================================================
Rot13Stream::~Rot13Stream()
{
}

//=========================================================================
scx::Condition Rot13Stream::read(void* buffer,int n,int& na)
{
  // Skip rot13 operation if not required.
  if (!m_rot_input) {
    return Stream::read(buffer,n,na);
  }

  // Read data into buffer
  scx::Condition c = Stream::read(buffer,n,na);

  // Apply rot13 transform to data in buffer
  char* out_ptr = (char*)buffer;
  for (int i=0; i= 'a' && c <= 'z') {
    // Perform transform on lowercase ASCII text
    c = 'a' + ((c - 'a' + rot) % 26);
  } else if (c >= 'A' && c <= 'Z') {
    // Perform transform on uppercase ASCII text
    c = 'A' + ((c - 'A' + rot) % 26);
  }
  // Anything else (numbers, symbols, control chars, etc) are unaltered
  return c;
}
```

The first thing to notice is that Rot13Stream is derived from scx::Stream, the base class for all stream classes. From this it inherits an interface for reading and writing data, amongst other things.

The key point is that any reading and writing done by subsequent streams associated with this socket will be done via our Rot13Stream, allowing us to modify the data before it is read or written. This is done simply by overriding the read() and write() methods as shown.

## Building the module
As with the previous example, building should be fairly straightforward provided SconeServer has been installed. However, as we now have multiple source files, we need to compile each one seperately and link the objects. This is best handles by a makefile, for example:

```Makefile
# ../examples/rot13/Makefile.example
CFLAGS = -Wall
LIBS =  -lsconex
OBJS = Rot13Module.o Rot13Stream.o

all: rot13

rot13: $(OBJS)
	g++ -shared -o $@ $(OBJS) $(LIBS)

%o: %.cpp:
	g++ $(CFLAGS) -c $<

clean:
	rm *.o core
```

Building the module is then just a matter of typing:

```bash
$ make
```

## Loading into SconeServer

Provided the module binary is located in SconeServer's module search path, it can be loaded with the SconeScript command:

```
insmod("rot13")
```

As before, add this to "sconeserver.conf" if you want the module to be loaded every time SconeServer starts.

## Using the module

The module will act as a filter to any module(s) following it in its route chain. To test it, we can create a chain and add our module followed by the [simple](https://www.sconemad.com/sconeserver/modules/simple/) module's echo service (which echoes back whatever it receives):

```
router.add("rot13echo");
 router.rot13echo.add("rot13",0,1);
 router.rot13echo.add("simple","echo");
 router.rot13echo.listen(ip.addr("localhost",9000));
```

The additional values (0 and 1) following "rot13" are arguments. These are passed to the module's connect() method when the chain is connected. For this module we use two arguments - flags to indicate whether the transform should be performed on the input and output respectively. In this case we have selected just the output to be transformed.

We also set the chain to listen for connections on TCP port 9000. We can then connect to the server using telnet and try it out:

```
$ telnet localhost 9000
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
abcdefg
nopqrst
gnat
tang
irk
vex
^]
telnet> q
Connection closed.
```

So there we have it - the characters we send are being transformed using rot13 and sent back!