It is possible to confirm that `.xpi` match sources.    
First, checkout sources from a [specific tag](https://github.com/lidel/ipfs-firefox-addon/tags) and build XPI package from them (`cfx xpi`).

Now you have two XPI files which are in fact just ZIPs with different extension.   
Unzip contents and compare manually or use one of one-liners below.

### Compare CRC-32 checksums present in XPI packages

One way to check for differences between two XPIs is to list sorted contents with CRC-32 checksum:

    unzip -v -l ipfs-firefox-addon1.xpi | cut -c 1-9,59-,49-57 | sort -k3

To compare two files in one command:

    diff <(unzip -v -l ipfs-firefox-addon1.xpi | cut -c 1-9,59-,49-57 | sort -k3) <(unzip -v -l ipfs-firefox-addon2.xpi | cut -c 1-9,59-,49-57 | sort -k3)

