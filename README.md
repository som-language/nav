# nav

Navigation: a grid of what an agent can stand on, built from a terrain, A* over it, and a path that is smoothed and followed.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/nav", "main")] }
```

Then `use nav`. The doc at the top of `nav.som` has an example.
