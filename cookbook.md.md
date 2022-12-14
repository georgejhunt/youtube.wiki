# MORE UP-TO-DATE: https://github.com/georgejhunt/youtube/wiki/Cookbook2

# Create a ZIM file from a YouTube playlist

The process of creating ZIM files from YouTube playlists uses many packages (programs) that are not included with Ubuntu.

These tools have been developed over many years by many people (Kiwix especially).  Finding the right mix is part of the challenge!

Strongly consider using the latest released version of these Kiwix libraries, so the ZIM files you build are more future-proof:

* [download.openzim.org/release/libzim](https://download.openzim.org/release/libzim/) **([install tips](#Libzim-install-tips))**
  * Source: [github.com/openzim/libzim](https://github.com/openzim/libzim)
* [pypi.org/project/zimscraperlib](https://pypi.org/project/zimscraperlib/)
  * Source: [github.com/openzim/python-scraperlib](https://github.com/openzim/python-scraperlib)

## Instructions

1. Working with [tubetools](https://github.com/georgejhunt/youtube/tree/tubetools/tubetools) (as of 2022-11-06 this is the name of the branch AND folder) and [youtube2zim](https://github.com/georgejhunt/youtube/tree/tubetools/youtube2zim) (also in the tubetools branch) requires you have a Google account, and are signed in.  This gives you access to playlists in your YouTube channel.

---
**Note**
> Youtube2zim requires a YouTube playlist as argument to generate a ZIM file. Channel owners can categorize their videos by grouping them in public playlists. Each of these playlists has a link to access it through the YouTube Data API (v3). 

> However, it happens that videos are present in several different playlists or that these videos are simply not in any public playlist. In these cases, you have to create a playlist to group these videos and use the link. To do this, a YouTube channel is required and the playlist must be public. The use of the API is subject to a daily quota that must be monitored to avoid unpleasant surprises. See [here](https://developers.google.com/youtube/v3/determine_quota_cost).
---

2. We originally recommended Ubuntu 20.04 (Python 3.8).
   * As of November 2022, we recommend Ubuntu 22.04 or 22.10 (each use Python 3.10).
   * If you prefer [Multipass](https://Multipass.run) to create an "instant" Ubuntu VM, or are running Ubuntu on bare metal, skip directly to Step 6.
3. Download a suitable Ubuntu ISO from: https://mirror.pit.teraswitch.com/ubuntu-releases/
   * Or use a closer mirror: https://launchpad.net/ubuntu/+cdmirrors
4. Load the Ubuntu ISO into a VirtualBox (vbox) VM.  General recommendations, if you're new to VirtualBox:
   * Make sure the virtual disk (.vdi file, i.e. virtual disk image) is big enough to hold twice the expected size of the largest ZIM file.
   * Enable guest extensions (under "devices" tab).
   * Enable shared folders with the host.
   * Enable bidirectional use of "Shared Clipboard".
   * Turn on Network Bridging: Devices -> Network -> Network Settings -> attached to "Bridged Adapter"
5. Consider backing up (cloning) your base VM, for quick reuse later.
6. Install the build dependencies, running as root:

```
apt update && apt upgrade
mkdir -p /opt/iiab
apt install wget build-essential libncursesw5-dev libssl-dev libsqlite3-dev \
     tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev ffmpeg \
     curl libzim-dev python3-virtualenv unzip ssh
virtualenv --python /usr/bin/python3 /opt/iiab/yt-venv
```

&nbsp; &nbsp; &nbsp; &nbsp;ALTERNATIVE: For a more recent Libzim (instead of `libzim-dev` provided by the OS's apt above) see [Libzim install tips](#Libzim-install-tips) below.

7. Enable the venv (virtual environment) and install some Python packages within it:

```
source /opt/iiab/yt-venv/bin/activate
pip3 install youtube2zim yt_dlp pytube zimscraperlib
pip3 install --upgrade google-api-python-client
pip3 install --upgrade google-auth-oauthlib google-auth-httplib2
pip3 install --upgrade oauth2client
```

8. Get the assets that will be copied into each ZIM:

```
cd /opt/iiab/yt-venv
git clone --branch tubetools https://github.com/georgejhunt/youtube
cd /opt/iiab/yt-venv/youtube
./get_js_deps.sh
```

9. Run youtube2zim with the [runtime options](https://github.com/georgejhunt/youtube/blob/tubetools/youtube2zim/entrypoint.py#L18-L193) you choose.

   Certainly you will need a [YouTube Data API key](https://developers.google.com/youtube/v3/getting-started) associated with your Google account.  If you're interested, read about their [daily quota of 10,000 units](https://developers.google.com/youtube/v3/guides/quota_and_compliance_audits) and [how these are used up](https://developers.google.com/youtube/v3/determine_quota_cost).

   Quick example:

```
#!/bin/bash -x
# top level options for youtube2zim

source /opt/iiab/yt-venv/bin/activate
python3 ./youtube2zim --api-key <39-CHARACTERS> --id <34-CHARACTERS> --type playlist --name first
```
---
**Note**
> If you want to create one ZIM file per playlist, use [youtube2zim-playlists](https://github.com/openzim/youtube#youtube2zim-playlists) instead, which is a wrapper around youtube2zim:  <!-- In our case, using a github repository for our development, here is an example command: -->
```
python3 ./youtube2zim/playlists --indiv-playlists --api-key <39-CHARACTERS> --type user --id <34-CHARACTERS> --playlists-name="<34-CHARACTERS>_en_playlist-{playlist_id}"
```
> See [entrypoint.py](https://github.com/georgejhunt/youtube/blob/5d2f11ee5d2113444f2fa23c395394582629e630/youtube2zim/playlists/entrypoint.py) for arguments, or run ```youtube2zim-playlists --help``` if you have the [pypi package](https://pypi.org/project/youtube2zim/) installed.
---

10. RESULT: Folder `/output` is created, containing the output ZIM file (e.g. 2.2 GB if using above playlist) and log file `run.log`
11. For now this cookbook focuses on just basic setup.  It will be refined with suggestions and/or examples.
12. Look for specific "footprints" which will serve as examples of how to use tubetools.
13. Get clear in your mind the difference between loading system software (apt install ...) vs installing Python programs in your venv with "pip install"
14. Searching for system programs involves "apt-cache search (look for item)" &mdash; whereas https://pypi.org makes it very challenging to find the correct Python package &mdash; there are so many of them from authors unknown.

NOTE from GH: As I often do, I started working on youtube2zim remotely over ssh.  But it turns out there is a lot of useful logging feedback that flows to display 0 (a local screen) that is not forwarded to a remote ssh session.  <!--to the youtube wiki!-->

## Libzim install tips

When you need to install libzim (in Step 6. above) here are 3 different ways:

1) Run `apt install libzim-dev` which installs libzim 7.2.0 from 2022-01-20 (on Ubuntu 22.04) or 7.2.2 from 2022-05-18 (on Ubuntu 22.10).
2) Or, install Kiwix's latest official release from https://download.openzim.org/release/libzim/
3) Or, install Kiwix's latest "nightly" build (experimental, risky) build from https://download.openzim.org/nightly/ if you're helping test Kiwix's very latest.

Example instructions to help with 2. or 3. above:

a) Run: `wget https://download.openzim.org/release/libzim/libzim_linux-x86_64-8.1.0.tar.gz`

b) Run: `tar xvf libzim_linux-x86_64-8.1.0.tar.gz`

c) Copy file `libzim.so.8.1.0` and its 2 symbolic links `libzim.so`, `libzim.so.8` from `libzim_linux-x86_64-8.1.0/lib/x86_64-linux-gnu` to directory:
`/usr/local/lib/x86_64-linux-gnu/`

d) Run: `ldconfig`
  * OPTIONAL: Run `ldconfig -p | grep libzim` to verify it's installed.
  * OPTIONAL: Run `ldd libzim.so` to look at its dependencies.

## Add a 1060×175 banner to your ZIM file

To make the served ZIM file look good, or just to reflect a personal taste, we need to do some small adjustments. It may be necessary to change the appearance by editing the css files in template/assets, but the most complicated is to provide youtube2zim with a custom banner. The reason is that the latter has a mechanism that resizes the provided image according to a logic that uses three different libraries: zimscraperlib, python-resize-image and pillow. More details on these later, let's first see how to create a banner or modify an existing one to get a satisfactory job.

Note: We use in our examples this royalty free creative commons image available at https://upload.wikimedia.org/wikipedia/commons/8/89/Pure-mathematics-formul%C3%A6-blackboard.jpg. To use it, launch youtube2zim with the argument --banner followed by the link of the image (local link not supported for the moment). In this case, an error is encountered if the provided link does not lead directly to the file. To make things easier, I upload the image to a github repository to have a stable link.

Before we create or modify anything, let's see what happens with our example image. When we provide the image, we see a special "resize" where only the top part of the image is displayed as a banner. What happens is that this 1600x264 image is resized to 1060x175 and then used. Since it is resized to 175 px in height, the width follows suit with the same ratio. The final result is enlarged to fill the space of the banner which is 1060x175 px. If this is not the desired result, how do you get a specific part of the image to be displayed?

### Tips

- How do I avoid destroying the high-resolution focus of my (original) input banner?
  - Always use an input banner that's exactly 1060x175 to avoid blurry results.
---    
> If your input banner is smaller than 1060x175, you're losing an opportunity to provide higher-resolution imagery.
> If your input banner is larger than 1060x175, it will be thumbnailed (scaled down) just enough to fit within 1061x176.  (Its X and Y dimensions will be scaled down in the same proportion.)
---
- Which part of my (original) input banner is actually used?
  - If your input banner is too tall, only its top will be used.
  - If your input banner is too wide, only its left side will be used.

- How to create a 1060x175 banner from a large photo?
We use inkscape, a quality vector graphics software, to do this. 
  - Open and create a blank document with this software. 
  - In the file tab, click on Document Properties (Shift+Control+D). In the side window that opens, enter the dimensions 1060 (width) and 175 (height) in px to resize the page.
  - Zoom in enough on the page to draw a rectangle in a color of your choice that is the same size as the page.
  - Now that the page is resized, import your image, again using the file tab (Ctrl+I) and drop it onto the page/rectangle.
  - Move, reduce or enlarge the image on the page/rectangle as you wish. Press Alt+Click to see if the part of the image you want to capture is inside the page. Thanks to the rectangle you drew on the page, you will be able to see a border around part of the image that will serve as a banner.
  - If you are happy with the highlighted area, go to the file tab and click on "Export PNG Image" (Shift+Control+E).
  - To make sure you are exporting the right part, click on the page option in the sidebar that opens.
  - Choose the target location for the export, enter a name and voila, you have a 1060x175 px banner to your liking.


### Code

- youtube2zim's `--banner` command-line help: [youtube2zim/entrypoint.py#L144-L146](https://github.com/openzim/youtube/blob/a108e002b4b5b3ddcd3bcf960e12a7288b1b2cb2/youtube2zim/entrypoint.py#L144-L146)
- Input banner will be "thumbnailed" automatically, if it's larger than 1060×175: [youtube2zim/scraper.py#L440](https://github.com/openzim/youtube/blob/a108e002b4b5b3ddcd3bcf960e12a7288b1b2cb2/youtube2zim/scraper.py#L440)
- 9 possible banner sizes result, depending on browser width: [youtube2zim/templates/assets/home.css#L406-L456](https://github.com/openzim/youtube/blob/a108e002b4b5b3ddcd3bcf960e12a7288b1b2cb2/youtube2zim/templates/assets/home.css#L406-L456)