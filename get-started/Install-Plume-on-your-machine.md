Plume installation is a straightforward process. You can install Plume on your machine by following the instructions below.

But above all, you need to know obviously what's your operating system. Plume is available on Linux, macOS, and Windows (note that other distributions will be supported in the future). 

So, let's get started with the installation process.

* You may download the latest release of Plume from the [official GitHub repository](https://github.com/plume-lang/plume/releases).
* Once you have downloaded the release, you can extract the archive and move the folder to a location of your choice.
* Then you can either add the Plume binary folder to your `PATH` environment variable or use the binary directly from the folder.
* You also have to set the `PLUME_PATH` environment variable to the standard library folder. This is necessary for the compiler to find the standard library.

```sh
export PATH=$PATH:/path/to/plume/bin
export PLUME_PATH=/path/to/plume/standard
```

## Install through Scoop

```shell
scoop bucket add plume-lang https://github.com/plume-lang/plume-bucket
```

Then you can install Plume:

```shell
scoop install plume-lang/plume
```

### Basic usage of Plume

Plume in its early stage just provides a basic CLI experience. You can only compile and run Plume programs. Here is a simple example of how to compile and run a Plume program:

With such a code:

```java
// my_program.plm
println("Hello world from Plume") 
```

Then run the following commands:

```sh
plumec my_program.plm # Outputs to my_program.bin
plume my_program.bin # Runs the program
```

That's it! You have successfully installed Plume on your machine and run your first program. Now you may be interested in learning more about the language basics features. 
```