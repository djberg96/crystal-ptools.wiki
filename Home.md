## What is ptools?

Originally short for "power tools", this is a port of my Ruby library called "ptools": https://github.com/djberg96/ptools

It is simply a collection of additional methods for the `File` class.

## What are the extra methods?

Most of the methods are file type checkers with a focus on images. These include:

* File.jpg?
* File.gif?
* File.ico?
* File.png?
* File.tiff?
* File.image?
* File.binary?

It also has some handy methods for simulating some bash command line functions:

* File.which
* File.whereis
* File.head
* File.tail
* File.wc

Note that the `File.wc` method is not quite identical to the Ruby version, as I decided to drop the "all" option.

These were not in the original ptools library, but were added here:

* File.readn

## Methods that fell by the wayside

The `File.touch` method was not ported since core Crystal already implements that method.