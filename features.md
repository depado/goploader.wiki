# Features

- [Server](#server)
- [Client](#client)
- [Curl and httpie](#curl-and-httpie)

## Server
- HTTPS only using [Let's Encrypt](https://letsencrypt.org/) and [Caddy Server](https://caddyserver.com/). *Note : This applies to [gpldr.in](https://gpldr.in), you're free to serve the content using another webserver and without https if you decide to host it on your own machine.*
- All files are encrypted upon reception (during reception) and decrypted when served.
- The key to decrypt files is **never** saved on the server.
- Choose to force users to download the file or display it in the browser when the mimetype is known.
- Set a total size limit for the uploads stored on disk.
- Disable the web ui or not.
- Statistics on the web page and in the logs.

## Client
- Upload directly from `stdin` in your terminal by piping or redirecting to the client.
- Upload a file by giving its path as an argument to the client.
- Nice progress bar display (percentage, upload speed, ETA).
- Take a screenshot of the whole screen or select a zone/window and upload it directly.
- Delay the process (useful when you want to switch desktop before actually taking the screenshot).
- Copy the returned URL directly in your clipboard.
- Tee mode when you pipe something to the client and still want to see the output.
- Specify the filename the server should store.
- Specify the lifetime of your file on the server and/or if it should be visible only once.

## Curl and httpie
Using curl or httpie, you can do almost everything the client does, except you'll probably have to pipe commands to the process. 

