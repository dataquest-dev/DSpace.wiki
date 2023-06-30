Welcome to the DSpace wiki!

[//]: # (This should be comment)

Contents:
- [Users](#Users)
- [Developers](#Developers)
- [Installing](#Installing)
- [List of guides](#list-of-guides)

# Users
If you are interested in using dspace, check out [the part of wiki for users](wiki/For-Users).

# Developers
Check out [[Developing frontend]] and [[Developing-backend]] and [[Developing dev-5]]

# Installing
See [[Installation]]

# About the composition of this project
Dspace consists of several parts. First of all it is
- Dspace backend (this repo) 
- [Dspace frontend](https://github.com/dataquest-dev/dspace-angular)

Both of those parts have installation and usage manual in this wiki in [[Installation]]

Then there is [Python REST API](https://github.com/dataquest-dev/dspace-python-api). It can be used for
data import to running dspace, tests and in general any interaction with running DSpace instance.
It uses [DSpace Python REST Client Library](https://github.com/the-library-code/dspace-rest-python)
created for Vanilla DSpace.

Extensive instructions are written in [README of that project](https://github.com/dataquest-dev/dspace-python-api#readme).
However, short instructions for import follow:
- update `const.py` and `import_db_const.py` with proper paths, passwords etc.
- manually copy `assetstore` folder into new dspace installation under `<docker-installation-folder>\assetstore` (usually `/dspace/assetstore`).
- use `docker build -t dspace_import . && docker run --name dspacedataimport dspace_import` to run data pump.