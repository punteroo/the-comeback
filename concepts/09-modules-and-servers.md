# Modules and a Tiny Web Server

> <img src="../static/nebula_fabulous.png" width="42" alt="Nebula"> "one page. one port. that's the whole bridge, gang." - Nebula

Back to [The Comeback](../README.md)

## Modules

A module is just someone else's Python file full of useful things. You bring it in with `import`.

```python
import os
import http.server
```

Python ships with a huge pile of these already installed, called the standard library. `os`, `csv`, `shutil`, `http.server` are all in there. You do not install them, you do not need pip, they are already on your machine.

Two ways to import, both fine:

```python
import socketserver              # then use socketserver.TCPServer
from socketserver import TCPServer   # then use TCPServer directly
```

## What a web server actually does

It sits there, listening on a **port**, waiting for someone to ask for a file. When a browser asks, it hands the file back. That is it. Nothing about it is mystical.

- **localhost** means this computer, right here. Nobody else on the internet can reach it.
- A **port** is just a numbered door. `8078` is a door nobody else is using.
- So `http://localhost:8078` means "ask my own machine, at door 8078, for the page".

## The pieces you need

```python
import http.server
import socketserver

PORT = 8078
handler = http.server.SimpleHTTPRequestHandler

with socketserver.TCPServer(("", PORT), handler) as httpd:
    httpd.serve_forever()
```

Three moving parts:

1. A **handler**, which decides what to do when a request comes in. `SimpleHTTPRequestHandler` already knows how to serve files from a folder, so you do not write it.
2. A **server**, which binds to the port and waits.
3. `serve_forever()`, which is the part that blocks and keeps running. Your terminal will look frozen <img src="../static/phae_dizzy.png" width="22" alt="dizzy">. It is not, it is working. Stop it with `Ctrl+C`.

## The gotcha <img src="../static/phae_surprised.png" width="28" alt="">

`SimpleHTTPRequestHandler` serves whatever folder the script is **running from**, not the folder the script lives in. If you get a file listing instead of your page, or a 404, you are almost certainly in the wrong folder. Either `cd` into the right one before running, or look at the handler's `directory` argument.

Also: a file called `index.html` is served automatically when you visit the root of the site. Any other name and you have to ask for it by name in the URL.

## Try this

1. Start the server in a folder with a couple of files and visit the address in your browser.
2. Rename your page to something other than `index.html` and see what the root shows you instead.
3. Stop it with `Ctrl+C`, then start it again on a different port and confirm the URL has to change too.

## Stuck? <img src="../static/phae_plead.png" width="28" alt="">

Ask puntero :3
