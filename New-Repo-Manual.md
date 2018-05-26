# New Repo Manual

## Basics

Check the help output

```bash
./newrepo [ -h / --help ]
```

Version info

```bash
./newrepo [ -v / --version ]
```

## Environment Variables

You can configure some parts of the tool by environment variables.

You can configure where the tool looks at for your root project space. `CODESPACE` is the variable to set. By default it is configured to look at `${HOME}/code`

```bash
export CODESPACE="${HOME}/<project-dir-name>"
```

Another environment variable you can set to configure the tool is `DIRNAME`. It is what the tool will call your new project directory. By default it is set to `new-project`.

```bash
export DIRNAME="<my-new-project>"
```

This is all for now. More later.