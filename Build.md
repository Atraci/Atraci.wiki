## Building Atraci

Build with:

```bash
$ grunt build
```

By default it will build for your current platform however you can control that by specifying a comma separated list of platforms in the platforms option to grunt:

```bash
$ grunt build --platforms=linux32,linux64,mac,win
```

You can also build for all platforms with:

```bash
$ grunt build --platforms=all
```