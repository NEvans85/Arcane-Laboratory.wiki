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

### news
* GET /api/news - returns all new articles (sorted by updated_at DESC)
* GET /api/news/:id - returns the data from a single news entity
## Frontend Routes
