# Routes
## API Endpoints

### users
* POST /api/users - register new users

### decks
* GET /api/decks - returns list of decks (filtered by format/updated_at)
* GET /api/decks/:id - returns single deck data. includes cards & attached comments
* POST /api/decks - saves a new deck
* PATCH /api/decks/:id - edits a deck
* DELETE /api/decks/:id - removes a deck

### comments
* POST /api/decks/:id/comments - adds a comment to a deck
* GET /api/decks/:id/comments - retrieves all comments for a deck

### cards
* POST /api/cards - saves a card to the database
* DELETE /api/cards/:id
(POST + DELETE used to maintain a LRU cache of recently accessed cards)
* GET /api/cards/:id - returns a single card(if id not in db/fetch from magicthegahtering.io API)
## Frontend Routes

* / - landing page if not logged in / deck index if logged in
* /signin
* /signup
* /users/:userId/decks - user deck index
* /decks/:deckId - deck view
* /decks/:deckId/edit - deck editor
* /cards - card lookup
* /cards/:cardId - individual card details
* /users/:userId - user profile
