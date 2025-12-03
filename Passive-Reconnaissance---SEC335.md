# Passive Reconnaissance

## Notes from the Lecture

### Active vs Passive Reconnaissance
* Passive Reconnaissance only looks for intel regarding information that is publically available; think snooping through instagram accounts or any information that might be available (emails, phone #s, etc)
* Active Reconnaissance interacts directly with the target, meaning that you might be looking to/accessing data/intel that is sensitive and could potentially affect them or anyone related to the data you're looking at

### Publicly Available Sources of info
* Domain Registration
    * Internet Corporation for Assigned Names and Numbers (ICANN)
    * Domain Registration (contact names, addresses, nameserver info)

* IP Address Registration
    * Internet Assigned Numbers Authority (IANA) - Five regions
        * AfriNIC - Africa
        * APNIC - Asia/Pacfic
        * ARIN - North America
        * LACNIC - Latin America and Caribbean
        * RIPE - Europe, Middle East, Central Asia

* Google Dorking
    * Google dorking leverages specific search operators to filter these results more precisely, often uncovering information that was never intended for public viewing, such as unprotected databases, configuration files, or login portals.
        * Notable [database](https://www.exploit-db.com/google-hacking-database) of advanced search operators to find and uncover information on the internet.

* Shodan
    * A [search engine](https://www.shodan.io/) for servers

### Common Passive Reconnaissance Tools

* TheHarvester
    * Command line tool to query multiple search engines (also DNS stuff), included in Kali
* NetCraft
    * Provides technical reports on other websites
* MetaGoofil
    * Kali utility that is designed for extracting metadata from public documents

## Metagoofil & Exiftool

Metagoofil is a tool developed by Christian Martorella. It features the ability to search and
extract metadata from local files or files located in a web page. This metadata can give us, the
pentester, an insight to the persons, names and emails leaked to these public documents, that
can be valuable for social engineering attacks. The tool generates an HTML report with the extracted information.

Commands typically look like this:

     metagoofil -d <domain> -t <filetypes> -l <search_limit> -n <download_limit> -o <output_dir> -f <output_file>

ExifTool is a powerful open-source tool for metadata extraction with support for several filetypes

Commands typically look like this:

     exiftool <filename_of_a_file>

Example of output from a exiftool command:

     ExifTool Version Number         : 12.50
     File Name                       : image.jpg
     Directory                       : .
     File Size                       : 2.3 MB
     File Modification Date/Time     : 2025:12:03 14:00:00-05:00
     File Access Date/Time           : 2025:12:03 14:05:00-05:00
     File Inode Change Date/Time     : 2025:12:03 14:00:00-05:00
     File Permissions                : -rw-r--r--
     File Type                       : JPEG
     File Type Extension             : jpg
     MIME Type                       : image/jpeg
     Exif Byte Order                 : Little-endian (Intel, II)
     Make                            : Canon