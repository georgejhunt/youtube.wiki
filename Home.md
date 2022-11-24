# Welcome to the youtube wiki!

The ZIM file format, being an open file format that stores wiki content for offline use, is a good candidate for non-wiki content as well. Thanks to the efforts of the openzim developers, it is possible to store youtube videos in a zim file using youtube2zim. This document, far from being an official guide, is a reference that details the lessons learned from multiple tests performed with youtube2zim and the workarounds used to perform any action during the process of generating and serving a ZIM file.

# Installation Tips
See the [cookbook](https://github.com/georgejhunt/youtube/wiki/cookbook.md).

# Customization
Youtube2zim may be functional, but we quickly run into some limitations if we want to extend its scope. During our tests,
the following needs were felt:
  - Submit to youtube2zim a list of previously created playlist
  - Display the details of the actions during the installation and create a log file
  - Provide youtube2zim with a list of ids and titles to replace the titles retrieved with the API
  - Change the appearance of web files served with custom banners

Each of the above customization needs is documented in its own section in the [cookbook page](https://github.com/georgejhunt/youtube/wiki/cookbook.md).
