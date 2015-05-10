
install Preen with npm `npm install -g preen`

create file `.bowerrc`

```json
{
  "scripts": {
    "postinstall": "preen"
  }
}
```
create `bower.json` with `bower init`

then add this

```json
{
  "dependencies": {
    "georgian-webfonts": "~0.2.0"
  },
  "preen": {
    "georgian-webfonts": [
      "*/BPG Arial.*",
      "*/BPG Nino Mtavruli.*",
      "*/BPG Nino Mtavruli Bold.*"
    ]
  }
}
```

now when you run `bower install` Preen will remove all unwonted fonts and leave only what you specified in `bower.json`
