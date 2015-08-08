# Installation:

Harness is bundled in a small Python framework. Python 3.4+ is required because the handler is implemented around the asyncio library. To install Python3.4 as an alternate install you can run the following commands:

`wget http://python.org/ftp/python/3.4.3/Python-3.4.3.tar.xz`
`tar xf Python-3.4.3.tar.xz`
`cd Python-3.4.3`
`./configure --prefix=/usr/local --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"`
`make && make altinstall`

Other than installing Python 3, installation only requires that you unzip the Harness folder to a location of your choosing. Currently the framework has only been tested on Kali Linux, and was not designed for Windows. 
