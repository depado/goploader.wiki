# Introduction


- [Presentation](#presentation)
- [Motivation](#motivation)
- [How it works](#how-it-works)
- [Technologies](#technologies)
- [Disclaimer](#disclaimer)
- [License](#license)

## Presentation

The philosophy of goploader is that it should be easy to share files. If you want to share a file with a few of your friends for example. It's also very sensitive that your files remain private to you and only you. That means that the person who hosts the server shouldn't be able to see what you're uploading and sharing, it's your property and goploader is only the medium. This service is only intended for sharing, not hosting. (You should never rely on goploader to keep your files)

This project is composed of a client and a server. Both are free (as in speech and as in beer) and you can install, tweak or do whatever you want with the code. If you want people to use your service with the official client, they will have to modify the `~/.config/goploader.conf.yml` file that is created on the first run.

## Motivation

First of all, I created goploader as a fun exercise to improve my Go skills. I wanted to create something useful. Goploader was inspired by the way 0bin works, meaning the files that are sent to the server are encrypted and only the person who uploaded the said file has the decryption key. 0bin encrypts (and decrypts) the file directly in the user's browser using Javascript. As I didn't want to rely on a browser, I had to make some compromises, so the server is in charge of encrypting/decrypting the file for the user. Refer to the [How it works](#how-it-works) section to learn more. 

Basically I merged omploader (which is a dead service now) and 0bin, and the idea was to have a client that would allow painless file upload while keeping the fact that the server quite never knows what's being uploaded. 

## How it works

The server and client aren't using a peculiar API, instead they just use multipart forms. This way, a curl command is simple to understand, and simple to use. This ensures that anyone needing to upload files to the server can do it even without a graphic interface or without advanced knowledge in networking (and without complicated JSON writing).

When the server receives an upload request, it does multiple steps.

- Create a unique identifier for the resource (1)`*`
- Create a unique key to encrypt the received data (2)`*`
- Create an AES cipher that uses the key generated in the second step`*`
- Pipe the file reception to that AES cipher`*`
- Pipe the output of the AES cipher to a file on disk`*`
- Process the whole file through that pipe
- Store the unique identifier (1) along with the name of the file and delete date in database
- Return the URL of the resource to the client in the form [scheme][name server]/v/(1)/(2)

All the steps with a `*` at the end are executed before receiving the file.

**Some notes about the file processing**

- The file is never read fully in memory. It is buffered, and immediately piped to the AES cipher. This ensures that the file is never fully stored in RAM unencrypted. Although, when the file is bigger than 50MB, a temporary file is created during the reception in `/tmp`. 
- The length of encryption/decryption key can be customized in the configuration file of the server. It defaults to 16.
- The server never stores the encryption/decryption key. It is generated once to process the file and is immediately forgotten once given back to the user. This also means that when serving a file, if the wrong key was given, a file will still be sent to the user, although the file will be total garbage.

## Technologies

The server and client try to keep things minimal.

- Client
  - Network part is pure Go
  - [github.com/atotto/clipboard](https://github.com/atotto/clipboard) : Clipboard
  - [github.com/cheggaaa/pb](https://github.com/cheggaaa/pb) : Progress bar
  - [github.com/ogier/pflag](https://github.com/ogier/pflag) : Posix flags
  - [github.com/mitchellh/go-homedir](https://github.com/mitchellh/go-homedir) : Home directory detection.
- Server
  - [github.com/GeertJohan/go.rice](https://github.com/GeertJohan/go.rice) : Resource embedding
  - [github.com/gin-gonic/gin](https://github.com/gin-gonic/gin) : HTTP framework and router
  - [github.com/boltdb/bolt](https://github.com/boltdb/bolt) : Embedded key/value datastore
  - [github.com/ogier/pflag](https://github.com/ogier/pflag) : Posix flags
  - [github.com/dchest/uniuri](https://github.com/dchest/uniuri) : Unique URI generator


## Disclaimer

As specified multiple times to people interested in the project, I don't provide any kind of warranty. People might tamper with the code on their own server, the only thing I can tell is that the version that runs on [gpldr.in](https://gpldr.in) is the exact version that is hosted on the Github repository. As a side note, I do store the IP of people uploading files to [gpldr.in](https://gpldr.in) for debugging purposes (and because I'm forced by law I think), although I never store the decryption key.

## License

See the [LICENSE](https://github.com/Depado/goploader/blob/master/LICENSE) file.

```
The MIT License (MIT)

Copyright (c) 2015 

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```