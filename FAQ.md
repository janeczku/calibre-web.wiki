### What should I do if installation fails with an `ImportError`?

Python loads features via modules. If a module is missing, you may see an `ImportError`.
In most cases, dependencies were installed in a different Python environment than the one used to run Calibre-Web.
Install dependencies in the active environment (for example via `pip install -r requirements.txt` and optional requirements when needed), then restart Calibre-Web.


### What do I do if I lose my admin password?

In all recovery methods, you need the exact admin account username.

If an email server is configured, you can reset the password yourself via the "Forgot password" flow on the login page.

If there is more than one admin on your instance, another admin can reset your password.
Otherwise, stop Calibre-Web and start it with the command-line option `-s [username]:[newpassword]` to set a new password.


### How do I back up Calibre-Web settings?

Calibre-Web settings are stored in `app.db` in your Calibre-Web settings directory (for example `~/.calibre-web`, or the path configured via `-p` / `CALIBRE_DBPATH`).
Back up `.key` as well, because it is required to decrypt encrypted values in `app.db`.
If you use Google Drive integration, also back up `gdrive.db`, `settings.yaml`, and the Google Drive credential files.


### Which OPDS readers work with Calibre-Web?

The following OPDS readers were tested successfully:
- Chunky on iOS (mainly for comics)
- TapTap Comic and Ebook Reader on iOS and Android
- JustRead on iOS and Android
- [BookShelves](https://getbookshelves.app/) on iOS, macOS and Android (login, catalog browsing, cover display and downloading work, tested with Calibre-Web 0.6.27)
- Calibre-Companion on Android (book download and viewing book details are supported, even though it does not use all standard OPDS features). Download works only with anonymous browsing enabled.
- Kybook 1/2/3 on iOS
- Megareader on iOS (download seems not to work)
- Moon+ on Android (cover pictures are only displayed with anonymous browsing enabled, tested with v4.5.7)
- Ebookdroid on Android (download only works with anonymous browsing enabled, tested with v2.6.3)
- Coolreader on Android (cover pictures are not supported, tested with v3.2.29-1)
- FBReader on Android (cover pictures are only displayed with anonymous browsing enabled, tested with v3.0.8)
- Librera Reader on Android (catalog browsing, downloading, and cover display work, tested with v8.9.158-fdroid)
- [KOReader](https://github.com/koreader/koreader) on Kobo, Kindle, Android, desktop OSes, and other platforms has a compatible OPDS browser
- [Foliate](https://johnfactotum.github.io/foliate/) on Linux (cover pictures are not supported)

Not all readers are used regularly, so behavior may change over time.

If there is no separate credential field (for example in Moon+ Reader), use a basic-auth URL (URL-encode special characters in username/password if needed):
```
https://<username>:<password>@calibre-web.example.com/opds
```


### Why do I get "download file" or "cover not found" errors?

Common causes are:
- reverse-proxy path/scheme/host misconfiguration (for example missing forwarded headers or script-name setup)
- incorrect file/folder permissions
- EPUB reader limitations or invalid EPUB files
For further diagnosis, check the Calibre-Web log. As an admin, you can open the log viewer directly from within the app.

For EPUB rendering, Calibre-Web depends on a browser-based reader stack. Some EPUB files are not fully specification-compliant, and reader-side limitations still exist, so certain files may fail to open or display correctly.



### Why doesn’t Calibre-Web support Calibre virtual libraries?

Virtual libraries are implemented as searches in Calibre's own query language. Supporting them would require reimplementing core Calibre search behavior, which is currently outside Calibre-Web's scope.


### What is the maximum file size that can be uploaded through Calibre-Web?

Calibre-Web can run with Tornado or Gevent, depending on your installation.
When running with Tornado, the configured request buffer is about 200 MB.
With Gevent, Calibre-Web itself does not enforce that same fixed upload limit, but reverse proxies/web servers in front of it often do. See the [Reverse Proxy configuration page](https://github.com/janeczku/calibre-web/wiki/Setup-Reverse-Proxy), especially the Nginx examples (`client_max_body_size`) for increasing upload limits.


### My file is smaller than 200 MB, but I get a "413 - Request Entity Too Large" error. Why?

If you are using a proxy or reverse proxy, it must also allow the upload size. Check proxy/web-server upload/body-size limits and increase them accordingly.
See the [Reverse Proxy configuration page](https://github.com/janeczku/calibre-web/wiki/Setup-Reverse-Proxy), especially the Nginx examples (`client_max_body_size`) for increasing upload limits.
For other reverse proxies, this generic 413 overview can also help: [https://www.keycdn.com/support/413-request-entity-too-large](https://www.keycdn.com/support/413-request-entity-too-large).


### Can Calibre-Web execute malicious code in an EPUB?

If you only organize EPUBs with Calibre-Web, their content is not executed.\
If you use the included EPUB reader, it is different:\
Calibre-Web unpacks the EPUB (a ZIP container) and serves its content to your browser. The browser then renders HTML/CSS/JavaScript from the book content.
So if malicious JavaScript is embedded (or linked) in the EPUB, the browser may interpret it unless browser-side protections prevent it.

If you are unsure, inspect the EPUB as a ZIP file and review/remove suspicious scripts, or use tools like the [Sigil EPUB Editor](https://github.com/Sigil-Ebook/Sigil).


### What can I do if cover extraction from PDF files fails?

Symptom: Calibre-Web logs a message like `WARNING - PDF extraction forbidden by ImageMagick policy: not authorized ...` during PDF uploads.
ImageMagick security policy often blocks PDF operations by default. In that case, allow PDF read access in `policy.xml` by changing:
`<policy domain="coder" rights="none" pattern="PDF" />`
to
`<policy domain="coder" rights="read" pattern="PDF" />`

Calibre-Web must be restarted after changing `policy.xml`.
Note: `policy.xml` is part of the ImageMagick installation and must be changed on the server where Calibre-Web is running. The ImageMagick policy file location varies by distribution and version.


### How can I add many books at once?

You can upload multiple books at once by selecting multiple files.
When using multi-file upload, keep the maximum upload size limits in mind (see the upload-size/413 entries above).
Another option is an external shell script that watches a folder and imports files via `calibredb`.
The script below must be executed regularly (for example via cron) and requires Calibre to be installed.

```
#!/bin/bash
if [ "$(ls -A [folder to watch] )" ]; then
     calibredb add -r "[folder to watch]" --library-path="[path to calibre library]"
     rm [folder to watch]/*
fi
```

For more information on automatically detecting new books and importing into your Calibre database, see [this guide](https://github.com/janeczku/calibre-web/wiki/Automatically-import-new-books-(Linux)).


### Why does Kobo Magic Link login fail on some setups?

Some Kobo devices have issues with the built-in browser when using non-standard ports.
Use a reverse proxy on a standard HTTPS port (typically 443), or use the normal username/password login flow.


### How can I keep non-ASCII filenames on disk?

To keep original non-ASCII characters (for example Korean/Chinese author names), disable the setting **Convert non-English characters in title and author while saving to disk**.


### How can I recover from an invalid SSL configuration?

If you configured invalid certificate/key paths for HTTPS, you can override them via command-line options `-c` and `-k`, then correct the paths in the web UI.


### How can I arrange and fill shelves?

You can add books one by one on the book detail page, or add many books from advanced-search results.
For automated bulk assignment, you can use scripts such as the [cps-shelf-adder script](https://github.com/OzzieIsaacs/cps-shelf-adder).
Shelf order can be changed on the shelf edit page via drag and drop.


### Can I use "Send to eReader" with the guest account?

In a single-user setup, you can use the guest account for sending books with **Send to eReader** by setting an eReader email address on the guest account.
This does not work well for multiple people sharing one guest account, because only one eReader email address can be linked per user.


### How does "Link Read Status to Calibre Custom Column" work?

In a single-user Calibre setup, you can use a Boolean custom column to track read/unread status and link it to Calibre-Web.
This only works correctly in a single-user setup. In multi-user setups, this shared column causes conflicts because one user's read-state changes become visible to all users.\
How to use the feature:
1. Open Calibre (desktop app), create a Boolean custom column, and name it accordingly (for example `Read Status`).
2. Restart Calibre when prompted, then close it.
3. Restart Calibre-Web.
4. Log in to Calibre-Web as admin and go to `Admin -> UI Configuration -> View Configuration`.
5. In **Link read/unread status to Calibre column**, choose the matching Boolean custom column and save.

Read/unread status is now identical in Calibre and Calibre-Web.


### How can I handle multiple Calibre libraries?

The recommended way is to run multiple Calibre-Web instances.
Instead of maintaining multiple code copies, use command-line options and separate settings databases. First, start Calibre-Web normally:\
`python3 [path to calibre-web]/cps.py`\
Configure the metadata.db path, set a unique logfile (for example `instance1.log`), and set a unique port (for example `8084`).
Then stop Calibre-Web and rename the generated `app.db` to something like `instance1.db`.
Repeat this for each instance you want to run. Then start all instances with `-p`:
```
nohup python3 [path to calibre-web]/cps.py -p /[path to calibre-web]/instance1.db
nohup python3 [path to calibre-web]/cps.py -p /[path to calibre-web]/instance2.db
...
nohup python3 [path to calibre-web]/cps.py -p /[path to calibre-web]/instanceN.db
```
`nohup` puts the process in the background.
For persistent setups, create separate service files for each instance.
Each instance should use a different local port (for example `127.0.0.1:8084`, `127.0.0.1:8085`, ...).
On Windows, use equivalent mechanisms (for example batch/scripts and Task Scheduler).


### Can Calibre and Calibre-Web access the same library at the same time?

If Calibre starts first, it often locks `metadata.db`, and Calibre-Web may fail to start.
If both applications modify metadata concurrently, conflicts and unpredictable results can occur.


### How can I upload covers in formats other than JPG?

Use **Upload from local drive** on the edit-book page.
For non-JPG cover formats (for example PNG/WEBP/BMP), Calibre-Web requires **Wand** and an **ImageMagick** installation to convert them to JPG.
Without Wand/ImageMagick, only `jpg`/`jpeg` cover uploads are supported.


### How many books are displayed in the Random/Discover section?

The random books page is generated on each request (also for OPDS).
It has no next page, and the number of books shown equals the configured **Books per page** value.


### Which image formats are supported in the comic reader?

The comic reader currently supports `jpg`, `jpeg`, `png`, `gif` (non-animated), and `svg`.


### Which types of custom columns are supported?

All custom-column types are supported except the two "Columns built from other columns" types.
For "Long text, like comments...", only the HTML-formatted variant is supported.


### How do I access an OPDS link for a specific shelf?

You can directly access a shelf as an OPDS feed:
```
https://calibre-web.example.com/opds/shelf/{shelf_id}
```

Do not add a trailing slash to the URL.
