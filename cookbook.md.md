# Welcome
## Communicate the Easiest Setup
#### General observations

The process of creating ZIM files from YouTube playlists uses many packages (programs) that are not included with Ubuntu.  These tools have been developed over many years by many people (Kiwix especially).  Finding the right mix is part of the challenge.

We originally recommended Ubuntu 20.04 (Python 3.8).  As of November 2022, we recommend Ubuntu 22.04 or 22.10 (each use Python 3.10).

Consider using these latest Kiwix library releases, to help ensure ZIM files are more future-proof:

* [download.openzim.org/release/libzim](https://download.openzim.org/release/libzim/) ([install tips](#Libzim-install-tips))
  * Source: [github.com/openzim/libzim](https://github.com/openzim/libzim)
* [pypi.org/project/zimscraperlib](https://pypi.org/project/zimscraperlib/)
  * Source: [github.com/openzim/python-scraperlib](https://github.com/openzim/python-scraperlib)

#### Proposed strategy

1. All work with [tubetools](https://github.com/georgejhunt/youtube/tree/tubetools/tubetools) (as of 2022-11-06 this is the name of the branch AND folder) and [youtube2zim](https://github.com/georgejhunt/youtube/tree/tubetools/youtube2zim) (also in the tubetools branch) requires you have a Google account, and are signed in (this gives you access to playlists in your YouTube channel).
2. If you prefer [Multipass](https://Multipass.run) to create an "instant" Ubuntu VM, or are running Ubuntu on bare metal, skip directly to Step 6.
3. Download a suitable Ubuntu ISO from: https://mirror.pit.teraswitch.com/ubuntu-releases/
   * Or use a closer mirror: https://launchpad.net/ubuntu/+cdmirrors
4. Load the Ubuntu ISO into a VirtualBox (vbox) VM &mdash; recommendations:
   * Make sure the virtual disk (.vdi file, i.e. virtual disk image) is big enough to hold twice the expected size of the largest ZIM file.
   * Enable guest extensions (under "devices" tab).
   * Enable shared folders with the host.
   * Enable bidirectional use of "Shared Clipboard".
   * Turn on Network Bridging: Devices -> Network -> Network Settings -> attached to "Bridged Adapter"
5. Consider cloning your vanilla VM, for quick reuse later.
6. Install the build dependencies:

```
sudo apt update && sudo apt upgrade
mkdir -p /opt/iiab
sudo apt install wget build-essential libncursesw5-dev libssl-dev \
     libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev \
     ffmpeg curl libzim-dev python3-virtualenv unzip ssh
sudo virtualenv --python /usr/bin/python3.8 /opt/iiab/yt-venv
```

&nbsp; &nbsp; &nbsp; &nbsp;ALTERNATIVE: If you want a more recent Libzim (instead of `libzim-dev` above, provided by the OS) see the [Libzim install tips](#Libzim-install-tips) below.

7. Enable the venv and install some python packages in it:

```
source /opt/iiab/yt-venv/bin/activate
pip3 install youtube2zim yt_dlp pytube zimscraperlib
pip3 install --upgrade google-api-python-client
pip3 install --upgrade google-auth-oauthlib google-auth-httplib2
pip3 install --upgrade oauth2client
```

8. Get the assets that will be copied into each ZIM:

```
cd /opt/iiab
git clone --branch tubetools https://github.com/georgejhunt/youtube
cd /opt/iiab/youtube
./get_js_deps.sh
```

9. I created a bash script to remember the options I wanted to start the program with:

```
#!/bin/bash -x
# top level options for youtube2zim

source /opt/iiab/youtube_env/bin/activate
python3 ./youtube2zim --api-key $API_KEY --id PLs2auPpToJpaFnv9vrgKE0BabUH0-1zlM --type playlist --name first
```

10. A folder was created at `/output` containing a ZIM file with a size of 2.2GB and a log file (run.log).
11. This cookbook is intended to focus on "setup". I will update it from time to time as I discover shortcomings as I work with a new vbox instance.
12. Look for specific "footprints" which will serve as examples of how to use tubetools.
13. Get clear in your mind the difference between loading system software (apt-get install ...) vs installing python programs in your venv with "pip install"
14. Searching for system programs involves "apt-cache search (look for item)". https://pypi.org is really challenging to find the correct python package -- there are so many of them from authors unknown.

NOTE from GH: As I often do, I started working on youtube2zim remotely over ssh.  But it turns out there is a lot of useful logging feedback that flows to display 0 (a local screen) that is not forwarded to a remote ssh session.  <!--to the youtube wiki!-->

### Libzim install tips

When you need to install libzim (in Step 6. above) here are 3 different ways:

1) Run `apt install libzim-dev` which installs libzim 7.2.0 from 2022-01-20 (on Ubuntu 22.04) or 7.2.2 from 2022-05-18 (on Ubuntu 22.10).
2) Or, install Kiwix's latest official release from https://download.openzim.org/release/libzim/
3) Or, install Kiwix's latest "nightly" build (experimental, risky) build from https://download.openzim.org/nightly/ if you're helping test Kiwix's very latest.

Example instructions to help with 2. or 3. above:

a) `wget https://download.openzim.org/release/libzim/libzim_linux-x86_64-8.0.1.tar.gz`

b) `tar xvf libzim_linux-x86_64-8.0.1.tar.gz`

c) Copy file `libzim.so.8.0.1` and its 2 symbolic links `libzim.so`, `libzim.so.8` from `libzim_linux-x86_64-8.0.1/lib/x86_64-linux-gnu` to directory:
`/usr/local/lib/x86_64-linux-gnu/`

d) Run `ldconfig`.  OPTIONAL: run `ldconfig -p | grep libzim` to verify it's installed.  OPTIONAL: Run `ldd libzim.so` to look at its dependencies.