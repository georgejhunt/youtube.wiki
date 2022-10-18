# Welcome 
## Communicate the Easiest Setup
#### General observations
* The process of creating ZIM files uses many packages (programs) that are not standard in a Linux installation image. The tools for generating zims have been developed over many years by many people. They have been tested, and probably work better, with somewhat older versions of things. Finding the right mix is part of the challenge. Hopefully, latest versions of the following dependencies have been tested on Ubuntu 22.04 with Python 3.10 and worked well to generate ZIM files off youtube playlists.
* [Libzim](https://github.com/openzim/libzim)
* [Zimscraperlib](https://github.com/openzim/python-scraperlib) (python-scraperlib)

However, for ease of use, the configuration instructions in this guide will assume ubuntu 20.04 installed in a vm.

#### Proposed strategy
1. All work with [tubetools](https://github.com/georgejhunt/youtube/tree/tubetools/tubetools) requires that you have a goodle account, and are signed in (this gives you access to playlists in your channel).
2. Download https://mirror.pit.teraswitch.com/ubuntu-releases/20.04.5/ (can use another close mirror from https://launchpad.net/ubuntu/+cdmirrors).
3. Load Ubuntu 20.04 iso on vbox -- assumes that most people can be running vbox on whatever machine they usse. To set up vbox:
    * Make sure to size the virtual disk (.vdi file) big enough.
    * Enable guest extensions (under "devices" tab)
    * Enable shared folders with the host.
    * Enable bidirectional use of "Shared Clipboard"
    * Turn on Network Bridging (Devices->Network->Network Settings->attached to "Bridged Adapter")
4. Create a virtual machine with a .vdi (virtual disk image) large enough to hold twice the expected size of the largest zim). I suggest that after Ubuntu 20.04 is running the way you want, that you create a clone, and use that, leaving the cloned image as backup and seed for another project or starting over. (Cloning takes less than a minute, but a full installation can take more than 30 minutes).
5. Install the build dependencies.

```
sudo apt update && sudo apt upgrade
mkdir -p /opt/iiab
sudo apt install wget build-essential libncursesw5-dev libssl-dev \
     libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev \
     ffmpeg curl libzim-dev python3-virtualenv unzip ssh
sudo virtualenv --python /usr/bin/python3.8 /opt/iiab/yt-venv
```
6. Enable the venv and install some python packages in it:
```
source /opt/iiab/yt-venv/bin/activate
pip3 install youtube2zim yt_dlp pytube zimscraperlib
pip3 install --upgrade google-api-python-client
pip3 install --upgrade google-auth-oauthlib google-auth-httplib2
pip3 install --upgrade oauth2client
```
7. Get the assets that will be copied into each zim:
```
cd /opt/iiab
git clone --branch tubetools https://github.com/georgejhunt/youtube
cd /opt/iiab/youtube
./get_js_deps.sh
```
8. I created a bash script to remember the options I wanted to start the program with:
```
#!/bin/bash -x
# top level options for youtube2zim

source /opt/iiab/youtube_env/bin/activate
python3.8 ./youtube2zim --api-key $API_KEY --id PLs2auPpToJpaFnv9vrgKE0BabUH0-1zlM --type playlist --name first
```
9. A folder was created at /output containing a zim file with a size of 2.2GB and a log file (run.log).
10. This cookbook is intended to focus on "setup". I will update it from time to time as I discover shortcomings as I work with a new vbox instance.
11. Look for specific "footprints" which will serve as examples of how to use tubetools.
12. Get clear in your mind the difference between loading system software (apt-get install ..) vs installing python programs in your venv with "pip install"
13. Searching for system programs involves "apt-cache search (look for item)". https://pypi.org is really challenging to find the correct python package -- there are so many of them from authors unknown.

NOTE: As I often do, I started working on youtube2zim remotely over ssh.  But it turns out there is a lot of useful logging feedback that flows to display 0 (a local screen) that is not forwarded to a remote ssh session.  <!--to the youtube wiki!-->

### Using Ubuntu 22.04 + libzim tips

Ubuntu 22.04 works great as of 2022-10-05 (with the instructions above).  When you need to install libzim, here are 3 different ways:

1) Run `apt install libzim` which installs libzim 7.2.0 from 2022-01-20 (easy!)
2) Install Kiwix's latest official release from https://download.openzim.org/release/libzim/
3) Install Kiwix's latest "nightly" (experimental, risky) build from https://download.openzim.org/nightly/ if you're helping test Kiwix's very latest.

Example instructions to help with 2. or 3. above:

a) `wget https://download.openzim.org/release/libzim/libzim_linux-x86_64-8.0.1.tar.gz`

b) `tar xvf libzim_linux-x86_64-8.0.1.tar.gz`

c) Copy 1 file `libzim.so.8.0.1` and its 2 symbolic links `libzim.so`, `libzim.so.8` from `libzim_linux-x86_64-8.0.1/lib/x86_64-linux-gnu` to directory:
`/usr/local/lib/x86_64-linux-gnu/`

d) Run `ldconfig`.  OPTIONAL: run `ldconfig -p | grep libzim` to verify it's installed.  OPTIONAL: Run `ldd libzim.so` to look at its dependencies.

---
#### Notes:
A recent test under Ubuntu 22.10 with two different versions of libzim (7.2.0 and 8.0.1) failed. The cause is not yet clear, but it is known to affect ffmpeg which did not find the libzimg.so.2 library. See the log at http://sprunge.us/yg4Rnu.