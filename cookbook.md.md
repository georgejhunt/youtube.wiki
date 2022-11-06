# Welcome 
## Communicate the Easiest Setup
#### General observations

The process of creating ZIM files uses many packages (programs) that are not standard in a Linux installation image. The tools for generating ZIM's have been developed over many years by many people.

Finding the right mix is part of the challenge. We originally assumed Ubuntu 20.04 (Python 3.8).

However, the instructions below also work well with Ubuntu 22.04 and 22.10 (Python 3.10) to generate ZIM files from YouTube playlists, using the latest Kiwix library releases below, to help ensure ZIM files will be more future-proof:
* [Libzim](https://github.com/openzim/libzim)
* [Zimscraperlib](https://github.com/openzim/python-scraperlib) (python-scraperlib)

#### Proposed strategy

1. All work with [tubetools](https://github.com/georgejhunt/youtube/tree/tubetools/tubetools) (as of 2022-11-06 this is the name of the branch AND folder) requires that you have a Google account, and are signed in (this gives you access to playlists in your YouTube channel).
2. If you prefer [Multipass](https://Multipass.run) to create an "instant" Ubuntu VM, or are running on bare metal etc, skip directly to Step 6.
3. Download Ubuntu ISO https://mirror.pit.teraswitch.com/ubuntu-releases/ (can use another close mirror from https://launchpad.net/ubuntu/+cdmirrors).
4. Load Ubuntu ISO on VirtualBox (vbox) -- assumes that most people can be running vbox on whatever machine they use. To set up vbox:
    * Make sure to size the virtual disk (.vdi file) big enough.
    * Enable guest extensions (under "devices" tab)
    * Enable shared folders with the host.
    * Enable bidirectional use of "Shared Clipboard"
    * Turn on Network Bridging (Devices -> Network -> Network Settings -> attached to "Bridged Adapter")
5. Create a virtual machine with a .vdi (virtual disk image) large enough to hold twice the expected size of the largest ZIM file). I suggest that after Ubuntu is running the way you want, that you create a clone, and use that, leaving the cloned image as backup and seed for another project or starting over. (Cloning takes less than a minute, but a full installation can take more than 30 minutes).
6. Install the build dependencies.

```
sudo apt update && sudo apt upgrade
mkdir -p /opt/iiab
sudo apt install wget build-essential libncursesw5-dev libssl-dev \
     libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev \
     ffmpeg curl libzim-dev python3-virtualenv unzip ssh
sudo virtualenv --python /usr/bin/python3.8 /opt/iiab/yt-venv
```

ALTERNATIVE: If you want a more recent Libzim (instead of `libzim-dev` provided by the OS above) see the [separate explanation](#using-ubuntu-2204-or-2210--Libzim-tips) below.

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
python3.8 ./youtube2zim --api-key $API_KEY --id PLs2auPpToJpaFnv9vrgKE0BabUH0-1zlM --type playlist --name first
```

10. A folder was created at `/output` containing a ZIM file with a size of 2.2GB and a log file (run.log).
11. This cookbook is intended to focus on "setup". I will update it from time to time as I discover shortcomings as I work with a new vbox instance.
12. Look for specific "footprints" which will serve as examples of how to use tubetools.
13. Get clear in your mind the difference between loading system software (apt-get install ...) vs installing python programs in your venv with "pip install"
14. Searching for system programs involves "apt-cache search (look for item)". https://pypi.org is really challenging to find the correct python package -- there are so many of them from authors unknown.

NOTE from GH: As I often do, I started working on youtube2zim remotely over ssh.  But it turns out there is a lot of useful logging feedback that flows to display 0 (a local screen) that is not forwarded to a remote ssh session.  <!--to the youtube wiki!-->

### Using Ubuntu 22.04 or 22.10 + Libzim tips

Ubuntu 22.04 or 22.10 work great as of 2022-10-20 (with the instructions above).  When you need to install libzim (in Step 6. above) here are 3 different ways:

1) Run `apt install libzim-dev` which installs libzim 7.2.0 from 2022-01-20 (on 22.04) or 7.2.2 from 2022-05-18 (on 22.10).
2) Or, install Kiwix's latest official release from https://download.openzim.org/release/libzim/
3) Or, install Kiwix's latest "nightly" (experimental, risky) build from https://download.openzim.org/nightly/ if you're helping test Kiwix's very latest.

Example instructions to help with 2. or 3. above:

a) `wget https://download.openzim.org/release/libzim/libzim_linux-x86_64-8.0.1.tar.gz`

b) `tar xvf libzim_linux-x86_64-8.0.1.tar.gz`

c) Copy file `libzim.so.8.0.1` and its 2 symbolic links `libzim.so`, `libzim.so.8` from `libzim_linux-x86_64-8.0.1/lib/x86_64-linux-gnu` to directory:
`/usr/local/lib/x86_64-linux-gnu/`

d) Run `ldconfig`.  OPTIONAL: run `ldconfig -p | grep libzim` to verify it's installed.  OPTIONAL: Run `ldd libzim.so` to look at its dependencies.

