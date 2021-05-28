# CLI Redesign

`miniweb` must provide a CLI for:

* running a `miniweb` server (SOCKS5 to handle DNS resolution and proxy-mapping, simple HTTP server for default/static content, reverse-HTTP proxying for external dev/app servers like `php -S` or `node` or `uvicorn` or whatever)

  * "system" settings (per user system, not per content/project location): SOCKS/HTTP/HTTPS ports, mini-CA root cert/key

  * "miniroot" settings (per content/project location): handler configuration (static content, reverse-proxy content, timing/error modes)

* spawning a browser instance configured to use a particular `miniweb` server
