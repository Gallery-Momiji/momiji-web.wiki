WIP

# Table of Contents
- [Introduction/Overview (INTRO)](#introductionoverview-intro)
- [UX Requirements (UXREQ)](#ux-requirements-uxreq)
- [General Queries (GENQY)](#general-queries-genqy)
- [Error Code/Output (ERROR)](#error-codeoutput-error)

# Introduction/Overview (INTRO)
- this is for a silent bidding system using tablets. browser based for portability
- all pieces for auction have a piece number: 3 digits (artist id), then a dash, then three other digits (piece id). E.g. 001-023.
- all pieces have a minimum bid preassigned
- all bidders have a unique number
- when a certain number of bids are hit, the piece is marked for inclusion in the live auction on Sunday
- making a bid requires a piece number, a bidder number, a bidder name (for redundancy checks), and a bid in whole dollars

General information about SQL database tables can be found here:
https://github.com/Gallery-Momiji/momiji-tables/blob/master/tables.md

# UX Requirements (UXREQ)
## A. bidding/index.html (UXREQ#1)
1. list of items available items (items will be populated by GENQY#1)
2. filter for faster selection
3. Selection via a button will open item.php?aid=ARTIST_ID&pid=PIECE_ID, where ARTIST_ID is the 'ArtistID' value and PIECE_ID will be 'MerchID' from the selected item.
## B. bidding/item.php (UXREQ#2)
1. Show current bid, number of bids, piece information (item info will be populated by GENQY#2)
2. Show files for submitting, including name, bidder number, bid amount
3. Add submit button (submission handled by GENQY#3)
4. Error handling for submission:
- All input must be populated
- Bid amount must be a whole positive non-zero number, i.e. regex: [1-9][0-9]*
- Output of GENQY#4 must not be null, elsewise show ERROR#1

# General Queries (GENQY)
## Items available for bidding (GENQY#1)
## Item information for bidding (GENQY#2)
## Submit bid (GENQY#3)
## Check if bidder exists (GENQY#4)

# Error Code/Output (ERROR)
## If no bidder is found (ERROR#1)