
# Architecture

## Server

For the purposes of this guide, and clarity, the Harness payload is the server and any TCP listener can be the client. For example, Harness will easily work with netcat; however, some of the more advanced features (e.g. ^import-module) built into Harness requires a companion handler that supports the built-in commands. 

## Native Client

The native Harness handler is contained within the _PSHandler_ module. The _PSHandler_ module implements the special command `^import-module` that gives Harness the ability to import modules across the wire without staging PowerShell scripts on a web server. _PSHandler_ is currently an experimental handler utilizing the Python asyncio library included in the Python 3.4 and above; however using asyncio is **not** necessarily required and implementing the `^import-module` command in other handlers should be straight forward. See [Development](https://github.com/Rich5/Harness/wiki/Development) section for implementation details.


# Special Commands

Harness is intended to allow the user to utilize their own PowerShell scripts as a custom toolkit, but there some special commands that give Harness additional functionality. Commands prefixed with the `^` character indicate that special handling is required. The special commands can be handled on the client side, server side, or both. For example, the `^import-module` function requires handling on both the client and server while the `^enable-format` command is only handled on the server side.  

# Multi-line Input

One of the nice features of the native PowerShell.exe in that users can enter multi-line input. This makes it easy to construct simple functions or more complex command sequences on the fly. Harness implements multi-line input using a simple accumulator loop in conjunction with a PowerShell syntax parser. Every command sent to the server is checked for syntax errors. If parse errors are found the server sets a flag, changes the prompt (e.g. >>) to indicate multi-line input, and starts accumulating input until the script is complete. To break out of multi-line input use the `^end` special command rather than attempt CTRL-C.




