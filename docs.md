# Development

[The complete game](index.html) includes the story, interface, styles, visuals, and Web Audio code. The source reveals all four endings.

## Local server

Run `python -m http.server 8000 --bind 127.0.0.1` from the project folder and open [localhost:8000](http://127.0.0.1:8000). File and HTTP sessions can use separate saves. Export progress before switching.

## Tests

Run `node --test tests/*.test.cjs`. The [test suite](tests/source.test.cjs) checks script syntax, story transitions, all four endings, choice timing, and save restoration.

Before release, test keyboard input, audio, screen sizes, and save recovery in a browser. Earlier screenshots show layout only. The capture process hid the storage warning.

[Game overview](README.md) · [Copyright](COPYRIGHT.md)
