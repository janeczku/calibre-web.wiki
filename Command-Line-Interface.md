## Command line options

Starting the script with `-h` lists all supported command line options.

`-p path` sets the location of the settings database (`app.db`).\
`-g path` sets the location of the Google Drive database (`gdrive.db`).\
`-c path` sets the SSL certificate file path (must be used together with `-k`).\
`-k path` sets the SSL key file path (must be used together with `-c`).\
`-o path` sets path and file name of the Calibre-Web logfile.\
`-v`, `--version` prints the current version and exits.\
`-i ip-address` limits the listening address of the server.\
`-m` forces the in-memory limiter backend (fallback if external limiter backend is misconfigured).\
`-s user:password` changes the password of `user` to `password` and exits.\
`-l` allows loading covers from localhost and local network.\
`-d` runs updater dry-run checks and exits afterwards.\
`-r` enables the public database reconnect route under `/reconnect`.

Starting Calibre-Web with `-k "" -c ""` disables SSL and falls back to plain HTTP so SSL settings can be corrected.

## Environment variables

Calibre-Web supports the following environment variables:

`SECRET_KEY` sets the key used to encrypt session cookies (if not set, Calibre-Web generates one).\
`COOKIE_PREFIX` adds a prefix to session cookies to avoid collisions on shared hosts.\
`CALIBRE_DBPATH` sets the directory used for Calibre-Web settings files (`app.db`, `calibre-web.log`, `gdrive.db`).\
`CALIBRE_PORT` sets the default listening port used while creating the settings database. Afterwards the port configured in the UI is used.\
`CALIBRE_RECONNECT` enables the reconnect endpoint (`<hostname>/reconnect`) to trigger a database reconnect.\
`CALIBRE_LOCALHOST` allows loading covers from localhost and local-network targets.\
`CALIBRE_UNIX_SOCKET` binds Calibre-Web to a Unix socket (requires gevent).\
`FLASK_DEBUG` logs to console and sets log level to DEBUG.\
`APP_MODE` sets the runtime mode (`production`, `development`, `test`). Do not set this on live servers.\
`CACHE_DIRECTORY` sets the thumbnail/cache directory (preferred).\
`CACHE_DIR` legacy fallback for cache directory, used only if `CACHE_DIRECTORY` is not set.\
`GOOGLE_SITE_VERIFICATION` sets the Google Search Console verification token used by Calibre-Web.\
`PROXY_SCRIPT_NAME` sets reverse-proxy script/prefix override (equivalent to `X-Script-Name`).\
`PROXY_SCHEME` sets reverse-proxy scheme override (equivalent to `X-Scheme` / `X-Forwarded-Proto`).\
`PROXY_HOST` sets reverse-proxy host override (equivalent to `X-Forwarded-Host`).\
`PROXY_PORT` sets reverse-proxy port override (appended/replaced on host handling when proxy rewriting is active).

`LISTEN_FDS` is used for systemd socket activation and is typically set by systemd, not manually.
