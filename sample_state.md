#State Shape

    {
      entities: {
        cards: {                                                   //Card data is fetched from API at magicthegathering.io
          409741: {                                                // state example for single card show request
            "multiverseid":409741,                                 // Unique card ID assigned by WotC
            "name":"Archangel Avacyn",                             // Card name
            "names":["Archangel Avacyn", "Avacyn, the Purifier"],  // Double-sided cards have 2 names
            "manaCost":"{3}{W}{W}",                                
            "colors":["White"],                                   // Array of all the colors the card is
            "type":"Legendary Creature — Angel",                   // Full type used for display
            "rarity":"Mythic Rare",                                // Some formats limit the rarirty of cards, this field will be used to check legality of cards in those formats
            "set":"SOI",                                           // Set is used for display this is different than printings.
            "text":"Flash\nFlying, vigilance\nWhen Archangel Avacyn enters the battlefield, creatures you control gain indestructible until end of turn.\nWhen a non-Angel creature you control dies, transform Archangel Avacyn at the beginning of the next upkeep.",
            "flavor":null,
            "power":"4",                                           // Only cards with type "Creature" have power and toughness.
            "toughness":"4",                                       // Power/toughness can be used for display and search queries. They are strings instead of numbers as some cards have dynamic values (ex: 1+*)
            "loyalty":null                                         // Only cards with type "Planeswalker" have loyalty
            "layout":"double-faced",                               // Double-faced cards will need different visual settings than single faced (ability to flip the card to see the back)
            "imageUrl":"http://gatherer.wizards.com/Handlers/Image.ashx?multiverseid=409741&type=card",
            "printings":["SOI"]                                    // Printings will be used for format legality. Some cards are reprinted in multiple sets.
            "legal_formats":["Commander", "Modern", "Legacy", "Vintage", "Shadows over Innistrad Block"]
                                                                   // legal_formats will be selected from cards.legalities portion of API response
          },
          702:{                                                    //example of cards slice for deck show action.
            "multiverseid":702,
            "name":"Feedback",
            "image_url":"http://gatherer.wizards.com/Handlers/Image.ashx?multiverseid=702&type=card"
            "legal_formats":["Commander", "Legacy", "Vintage"]     //used for deck legality check
          },
          
        },
        decks: {
          1: {                                                     // example of deck slice for deck show action
            "id": 1,
            "creator_id":1,                                        // id of the user who created the deck
            "mainboard":{409784:4, 417605:4, 409741:3, ...],      // Deck is seperated into Mainboard and sideboard
            "sideboard":[401897:4, ...],                          // cards are listed by multiverseId:count
            "commander":null                                       // Only used for commander decks. Legality of commander deck is determined by commander's color identity. Commander must have supertype "Legendary" and type "Creature"
            "upvotes":6,                                           // incremented by upvote button
            "views":30,                                            // incremented on url visit (integrate with controller?)
            "title":"Mardu Vehicles",
            "description":"Uses undercosted creatures and vehicles to aggressivly attack the opponent."   
          },
          2: {                                                     // Example of deck slice for deck index action 
            "id":2,
            "title":"Dinosaur Ramp",
            "creator_id":4,
            "upvotes":27,
            "created_on":<Date>,
            "comments":30
          },
          3: {...},
        },
        comments: {
          1: {
            "id":1,
            "author_id":1,                                        
            "deck_id":1,                                           // id of associated deck
            "body":"Wow, this seems super powerful.",
            "comment_id": null,                                    // id of comment which this is a response to (optional)
          },
          2: {...},
        },
        
      },
      auth: {                                                      
        "current_user":{
          "user_id":1,
          "name":"username",
        }
      }
      ui: {
        "loading":false
      }