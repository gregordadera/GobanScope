# GopherScope

**Code intelligence for Go over MCP.**

> **Status: planned.** Nothing is built yet, and there is nothing to install. It follows its siblings
> [EcmaScope](https://github.com/gregordadera/EcmaScope) (TypeScript and JavaScript) and
> [SerpentScope](https://github.com/gregordadera/SerpentScope) (Python). Star or watch this repository to hear when it
> begins.

## What it is meant to become

GopherScope is planned as a local [MCP](https://modelcontextprotocol.io) server for Go projects. It will read a module
or a workspace and let your AI agent ask about its structure instead of searching through files:

- which packages, types, functions and methods a project has, and where they are declared,
- how they hang together: which type satisfies which interface, what a package imports, who calls whom,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a Go service can stand next to a TypeScript frontend or a C# backend in the same
world.

## Safe with projects you do not trust

Reading a project must never run it. Like its siblings, GopherScope will:

- never build, test or run the project, never run `go generate` or cgo, and never download modules;
- read `go.mod` and `go.work` as data only;
- read nothing outside the project and write nothing but the model you ask for.

## License

Free and open source under the [Apache License 2.0](LICENSE). Copyright © 2026 Gregor Dadera.

## Family

GopherScope belongs to a small family of code-model servers for CodeCivitas, all named *…Scope*:
[EcmaScope](https://github.com/gregordadera/EcmaScope) for TypeScript and JavaScript,
[SerpentScope](https://github.com/gregordadera/SerpentScope) for Python,
[ElephantScope](https://github.com/gregordadera/ElephantScope) for PHP and
[IslandScope](https://github.com/gregordadera/IslandScope) for Java and Kotlin.

*The Go gopher was designed by Renée French. GopherScope is not affiliated with the Go project or Google.*
