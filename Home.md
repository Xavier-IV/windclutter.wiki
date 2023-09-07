## Welcome!

This is the wiki for WindClutter.

- [Developers Guide](https://github.com/Xavier-IV/windclutter/wiki/Developer)

WindClutter aims to provide better developer experience on large project.

Quickly develop your application with TailwindCSS without worry of its aftermath.

**This is a bleeding edge project! Use with caution ⚠️**


## Getting started

To get started, install WindClutter into your system.

```bash
$ gem install windclutter

$ windclutter install
```

Head over to your desired project, and init windclutter.

Let's say its a `bigtodo` project.

```
bigtodo

src/
├─ index.html
```

```bash
$ windclutter project use bigtodo

$ windclutter analysis file src/index.html

# output
{"px-4"=>1, "py-2"=>1, "bg-primary-100"=>1}
```

## Concept

Currently the CLI is pretty barebone, but I'm planning to add more and more functionalities to it.