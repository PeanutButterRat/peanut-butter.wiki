<a name="wiki-top"></a>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#hello-world">Usage</a></li>
  </ol>
</details>

## Hello World

As with any programming language, let's start with a simple hello world example. Create `hello_world.pb` with the following text inside:

```
print "Hello, World!"
```

Then to compile and run the program, use `cpbpl` and `pbpl` respectively.
```sh
cpbpl hello_world.pb
pbpl hello_world.nut  # Notice the change in file extension.
```

After compiling, the file extension changes from `.pb` to `.nut`. The `.nut` file is the compiled bytecode format for the Peanut Butter Virtual Machine, similar to how a `.class` file works in Java.


<p align="right">(<a href="#wiki-top">back to top</a>)</p>