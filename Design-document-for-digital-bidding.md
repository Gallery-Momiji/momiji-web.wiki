WIP

Overview
- this is for a silent bidding system using tablets, browser based for portability
- all pieces for auction have a piece number: 3 digits (artist id), then a dash, then three other digits (piece id). E.g. 001-023.
- all pieces have a minimum bid preassigned
- all bidders have a unique number
- when a certain number of bids are hit, the piece is marked for inclusion in the live auction on Sunday
- making a bid requires a piece number, a bidder number, a bidder name (for redundancy checks), and a bid in whole dollars
- a bid must exceed the minimum bid or prior bid if present
- a bidder cannot bid twice in a row (at the moment, I'm not sure if we want them to have the ability to raise their bid)

UI design idea:
- list/dropbox for item in index.html, include search/filter for faster selection
- Go to result page after selecting a piece, e.g. with result.php?aid=ARTIST_ID&pid=PIECE_ID
- Show current bid, number of bids, piece information
- Allow submitting a bid requiring a name, bid number, bid amount
- Handle missing or invalid bid number, blank name, invalid bid, bid amount being [smaller than last bid OR smaller than min bid]