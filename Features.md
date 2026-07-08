Each major new capability or modification is referred to as a Feature. Each new Development release contains one or more new Features.

# Version 1.1.3

Fixes Issue https://github.com/bfristensky/BioLegato/issues/7 Change case deletes GenBank annotation

# Version 1.1.2

## About - Citation for BioLegato paper in BMC Bioinformatics
The About menu item under Help now has the full literature citation to the BMC Bioinformatics paper.
<br><br>
DataCanvas.java - Changes to this canvas are inherited by other canvases



## New Platform: macos-arm64
We want to add two new platforms to those recognized by BioLegato: macos-arm64 and linux-arm64.<br>
<br>
pcd.jjt - added ARM64 as an architecture<br>
SystemToken.java - added ARM64 as an architecture<br>
PCDMenuVisitor - added ARM64 as an architecture<br>
PCDConstants.java - added ARM64 as an architecture and macos as a platform<br>

## Export to CSV/TSV no longer encloses cells in double quotes
Enclosing cells in double quotes was originally in BioLegato for compatability with Excell. Excell now can read fields without quotes. Especially for TSV files, enclosing cells in quotes is unnecessary, and added complexity to reading files. <br><br>
TSVFile.jj, CSVFle.jj - commented out lines that added double quotes to cells.