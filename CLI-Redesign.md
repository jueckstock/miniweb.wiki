# `miniweb` CLI
The CLI must be simplified, with support for launching a SOCKS-proxied browser _removed_ into a separate, dedicated CLI tool.

Proposed usage:

```
usage: miniweb [options] [ROOT (default=.)]

Options:

    -c CA_ROOT_DIR (default=~/.miniweb): where to find (or store, if creating the first time)
                                         the miniCA root key/cert (and any cached per-domain keys/certs)
                                         for terminating HTTPS

    -p SOCKS5_PORT (default=1080): the TCP port on which to serve SOCKS5 clients (i.e., the user's browser)

Arguments:

    ROOT (default=.): miniroot directory containing "minidomain" sub-directories

MiniDomains:

    A _minidomain_ directory represents a Web domain.  Its name must be a valid DNS name.
    It contains one or both of

        (1) a top-level `.miniweb` TOML file defining handler rules for various sub-paths

        (2) a static HTTP webroot directory/file structure (default handler behavior)
```

The syntax and semantics of each minidomain's `.miniweb` file is the subject of [[Config Redesign]].

The old CLI allowed manual specification of the HTTP/HTTPS server ports to which the SOCKS proxy would redirect clients.
This level of control is not essential.
The new design should bind both the built-in HTTP and HTTPS server endpoints to ephemeral service ports and simply forward SOCKS clients to those (as always, just without letting the user pick what they are).

The old CLI included optional flags that triggered the launch of a selected browser to open a selected URL via the `miniweb` SOCKS server.
This ability (automatically configuring a browser to use a particular SOCKS server while opening a URL) is very useful, but it is not a core feature of the `miniweb` server and should not be cluttering up `miniweb`'s CLI.

# SOCKS-Browser CLI

The rather hacky open-URL-in-browser-configured-to-use-the-`miniweb`-SOCKS-server CLI features need to be refactored out into a separate CLI tool.

Brief looking around (e.g., at the Python stdlib's `webbrowser` [module](https://docs.python.org/3/library/webbrowser.html)) indicates browser-launching is a non-trivial endeavor, especially to get beyond just "open this URL in some default browser" but actually specifying things like new-tab vs. new-window (let alone SOCKS settings).

Might want to see about enhancing an existing library (like Python's `webbrowser` stuff) and writing the launcher tool with that.

Proposed usage:

```
usage: sockit [options] [ARGS] URL

Options:

    -p PORT (default=1080): SOCKS proxy port to use

    [more TBD; selecting browser type/executable? options for temporary user profile? etc.]

ARGS:
    
    All non-option arguments prior to the last (i.e., URL) are passed as-is
    as extra CLI arguments to the browser invocation.

URL:

    The URL to launch

```

