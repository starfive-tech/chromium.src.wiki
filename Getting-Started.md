# Chromium Browser for RISC-V

## System requirements

* A 64-bit Intel machine with at least 8GB of RAM. More than 16GB is highly recommended.
* At least 100GB of free disk space.
* You must have Git and Python v3.6+ installed already (and python3 must point to a Python v3.6+ binary).

## Install `depot_tools`

Clone the `depot_tools` repository:

`$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`

Add `depot_tools` to the end of your `PATH` (you will probably want to put this in your `~/.bashrc`). Assuming you cloned `depot_tools` to `/path/to/depot_tools`:

`$ export PATH="$PATH:/path/to/depot_tools"`

When cloning `depot_tools` to your home directory **do not** use `~` on `PATH`, otherwise `gclient runhooks` will fail to run. Rather, you should use either `$HOME` or the absolute path:

`$ export PATH="$PATH:${HOME}/depot_tools"`

## Get the code

Create a `chromium` directory for the checkout and change to it (you can call this whatever you like and put it wherever you like, as long as the full path has no spaces):

`$ mkdir ~/chromium && cd ~/chromium`

Download the `gclient` configuration file:

`$ wget https://raw.githubusercontent.com/rebeccasf/nwjs.config/master/gclient_main -O .gclient`

Run `gclient sync` to sync the source code into the directory:

`$ gclient sync`
