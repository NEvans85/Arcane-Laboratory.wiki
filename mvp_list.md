# MVP List

1. New Account Creation, login, and demo login
2. Production README
3. Hosting on Heroku
4. Card Search
    * Users can search for cards via one or more parameters
      + Card Name
      + Color
      + Card Type
      + Card Text
      + Format
      + Set
    * Displays a list of cards which match criteria
    * Individual Card detail is displayed on selection from results
    * API integration (magicthegathering.io) for operation
    * Adequate Styling
    * Smooth-Bug-Free Operation
5. Deck Builder
    * Utilizes Card Search Functionality to allow users to find then add cards for their deck
    * creates a sorted, text-based representation of the deck (potentially share elements with deck view)
    * Adequate Styling
    * Smooth, Bug_free Operation.
6. Deck Index and View
    * Deck index shows "top" decks for each format
      - "top" determined by upvotes
    * Deck view presents a list of cards in deck organized card type
    * Adequate Seeding for Proof of Concept
    * Adequate Styling
    * Bug-Free, smooth operation
7. Comments
    * Registered users can leave comments to decks in deck view.
    * Comments are displayed in deck view.
    * Adequate Seeding for Proof of Concept
    * Adequate Styling
    * Smooth, bug-free adding and displaying of comments

## Bonus
8. View Card in popup when hovering over card in deck view
9. Improve deck index
    - Deck index shows top deck in a variety of categories 
        + most comments
        + most recent
        + most upvotes (bonus)
9. User Profile Page
    * Provides list and statistics for user activity
      + decks posted
      + comments posted
      + user settings
    * Smooth Bug-Free Operation
    * Adequate Seeding for proof of concept
10. Core Formats Legality
    * checks the legality of a deck for formats determined by set inclusion.
      + Standard
      + Modern
      + Legacy
    * Displays legality information in deck view and deck editor
    * Smooth, Bug-free Operation
11. Deck Analytics
    * Color
    * Converted Mana Cost
    * Styling
    * Bug-Free operation
12. Additional Format Legality
    * Pauper
        + Only allow cards which have been printed with rarity "Common"
    * Vintage
        + Accounts for cards which have legality "Restricted" (only 1 copy allowed)
    * Commander
        + Decks have 1 commander and all cards in deck must have only Color Identities which that commander has
        + Only 1 copy of any card except basic lands
13. Drag and Drop functionality in deck builder
14. Deck Goldfishing
    * Gives users a place to test decks' functionality
        - Generates a randomized collection of cards based on deck contents.
        - Produces a sample hand
        - Lets players draw cards
        - Gives users a virtual gameboard to "play" cards