### Requirements
Java Runtime Environment.

Ubuntu: `sudo apt-get install default-jre`

### Install

- Open [GitHub Wiki-java-tools project page](https://github.com/MarcoFalke/wiki-java-tools/releases).
- Find the last `Imker` release.
- Download Imker_vxx.xx.xx**.zip** archive
- Extract the .zip file
- Run as follow :
  - On Windows : start the .exe file.
  - On Ubuntu, open shell then : `$java -jar imker-cli.jar -o ./myFolder/ -c 'CategoryName'`

### Manual
```
Imker -- Wikimedia Commons batch downloading tool.

Usage: java -jar imker-cli.jar [options]
  Options:
    --category, -c
       Use the specified Wiki category as download source.
    --domain, -d
       Wiki domain to fetch from
       Default: commons.wikimedia.org
    --file, -f
       Use the specified local file as download source.
  * --outfolder, -o
       The output folder.
    --page, -p
       Use the specified Wiki page as download source.

The download source must be ONE of the following:
 ↳ A Wiki category (Example: --category="Denver, Colorado")
 ↳ A Wiki page (Example: --page="Sandboarding")
 ↳ A local file (Example: --file="Documents/files.txt"; One filename per line!)
```
### Note
There are also ways to use a category name as input, then to do API queries in order to get the list of files, download them. See [this pen](https://codepen.io/hugolpz/pen/ByoKOK).
