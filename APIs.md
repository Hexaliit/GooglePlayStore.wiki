# Documentation of APIs

### /api/apps
- List of all applications
- Example
```
{
"current_page": 1,
"data": [
{
"id": 2,
"name": "Photo Editor & Candy Camera & Grid & ScrapBook",
"category": "ART_AND_DESIGN",
"rating": "4.1",
"reviews": "159",
"size": "19M",
"installs": "10,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Art & Design",
"last_update": "January 7, 2018",
"current_version": "1.0.0",
"android_version": "4.0.3 and up",
"created_at": "2020-12-31T16:10:34.000000Z",
"updated_at": "2020-12-31T16:10:34.000000Z"
}
],
"first_page_url": "http://se.bot-telegram99.ir/api/apps?page=1",
"from": 1,
"last_page": 1018,
"last_page_url": "http://se.bot-telegram99.ir/api/apps?page=1018",
"links": [
{
"url": null,
"label": "&laquo; Previous",
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=1",
"label": 1,
"active": true
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=2",
"label": 2,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=3",
"label": 3,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=4",
"label": 4,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=5",
"label": 5,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=6",
"label": 6,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=7",
"label": 7,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=8",
"label": 8,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=9",
"label": 9,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=10",
"label": 10,
"active": false
},
{
"url": null,
"label": "...",
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=1017",
"label": 1017,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=1018",
"label": 1018,
"active": false
},
{
"url": "http://se.bot-telegram99.ir/api/apps?page=2",
"label": "Next &raquo;",
"active": false
}
],
"next_page_url": "http://se.bot-telegram99.ir/api/apps?page=2",
"path": "http://se.bot-telegram99.ir/api/apps",
"per_page": 20,
"prev_page_url": null,
"to": 20,
"total": 20348
}
```

### /api/app/10916
- Show the certain App with comments
- Example
```
{
"app": {
"id": 10916,
"name": "10 Best Foods for You",
"category": "HEALTH_AND_FITNESS",
"rating": "4",
"reviews": "2490",
"size": "3.8M",
"installs": "500,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone 10+",
"genres": "Health & Fitness",
"last_update": "February 17, 2017",
"current_version": "1.9",
"android_version": "2.3.3 and up",
"created_at": "2020-12-31T16:13:09.000000Z",
"updated_at": "2020-12-31T16:13:09.000000Z"
},
"comments": {
"data": [
{
"id": 64297,
"app": "10 Best Foods for You",
"review": "a8555",
"sentiment": "1",
"sentiment_polarity": "2",
"sentiment_subjectivity": "2",
"created_at": "2021-01-01T12:00:40.000000Z",
"updated_at": "2021-01-01T12:00:40.000000Z"
            }
       ]
}
```

### /api/app/free
- List of free Apps
- Example
```
"data": [
{
"id": 2,
"name": "Photo Editor & Candy Camera & Grid & ScrapBook",
"category": "ART_AND_DESIGN",
"rating": "4.1",
"reviews": "159",
"size": "19M",
"installs": "10,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Art & Design",
"last_update": "January 7, 2018",
"current_version": "1.0.0",
"android_version": "4.0.3 and up",
"created_at": "2020-12-31T16:10:34.000000Z",
"updated_at": "2020-12-31T16:10:34.000000Z"
}
     ]
```
### /api/paid
- List of Paid Apps
- Example
```
"data": [
{
"id": 2173,
"name": "All-in-One Mahjong 3",
"category": "FAMILY",
"rating": "4.4",
"reviews": "38",
"size": "16M",
"installs": "100+",
"type": "Paid",
"price": "$0.99",
"content_range": "Everyone",
"genres": "Board;Brain Games",
"last_update": "June 14, 2018",
"current_version": "20180609",
"android_version": "4.0 and up",
"created_at": "2020-12-31T16:10:46.000000Z",
"updated_at": "2020-12-31T16:10:46.000000Z"
}
     ]
```
### /api/genres
- List all genres
- Example
```
[
"Action",
"Action;Action & Adventure",
"Adventure",
"Adventure;Action & Adventure",
"Adventure;Brain Games",
"Adventure;Education",
"Arcade",
"Arcade;Action & Adventure",
"Arcade;Pretend Play",
"Art & Design",
"Art & Design;Action & Adventure",
"Art & Design;Creativity",
"Art & Design;Pretend Play",
"Auto & Vehicles",
"Beauty",
"Board",
"Board;Action & Adventure",
"Board;Brain Games",
"Board;Pretend Play",
"Books & Reference",
"Books & Reference;Creativity",
"Books & Reference;Education",
"Business",
"Card",
"Card;Action & Adventure",
"Card;Brain Games",
"Casino",
"Casual"
]
```
list of Apps of a specific genre:
#### /api/genre/Card
- Example
```
"data": [
{
"id": 1658,
"name": "Solitaire",
"category": "GAME",
"rating": "4.7",
"reviews": "254258",
"size": "23M",
"installs": "10,000,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Card",
"last_update": "August 1, 2018",
"current_version": "2.137.0",
"android_version": "4.1 and up",
"created_at": "2020-12-31T16:10:43.000000Z",
"updated_at": "2020-12-31T16:10:43.000000Z"
}
     ]
```
### /api/categories
- Lists all categories
- Example
```
[
"1.9",
"ART_AND_DESIGN",
"AUTO_AND_VEHICLES",
"BEAUTY",
"BOOKS_AND_REFERENCE",
"BUSINESS",
"Category",
"COMICS",
"COMMUNICATION",
"DATING",
"EDUCATION",
"ENTERTAINMENT",
"EVENTS",
"FAMILY",
"FINANCE",
"FOOD_AND_DRINK",
"GAME",
"HEALTH_AND_FITNESS",
"HOUSE_AND_HOME",
"LIBRARIES_AND_DEMO",
"LIFESTYLE",
"MAPS_AND_NAVIGATION",
"MEDICAL",
"NEWS_AND_MAGAZINES",
"PARENTING",
"PERSONALIZATION",
"PHOTOGRAPHY",
"PRODUCTIVITY",
"SHOPPING",
"SOCIAL",
"SPORTS",
"TOOLS",
"TRAVEL_AND_LOCAL",
"VIDEO_PLAYERS",
"WEATHER"
]
```
list of Apps of a specific category:
#### /api/genre/Tools
- Example
```
"data": [
{
"id": 3235,
"name": "Moto File Manager",
"category": "TOOLS",
"rating": "4.1",
"reviews": "38655",
"size": "5.9M",
"installs": "10,000,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Tools",
"last_update": "February 1, 2018",
"current_version": "v3.7.93",
"android_version": "5.0 and up",
"created_at": "2020-12-31T16:10:51.000000Z",
"updated_at": "2020-12-31T16:10:51.000000Z"
}
     ]
```
### /api/rating?from=3&to=4
- Lists Apps Between Specific Rating Range:
- Example 
```
"data": [
{
"id": 3,
"name": "Coloring book moana",
"category": "ART_AND_DESIGN",
"rating": "3.9",
"reviews": "967",
"size": "14M",
"installs": "500,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Art & Design;Pretend Play",
"last_update": "January 15, 2018",
"current_version": "2.0.0",
"android_version": "4.0.3 and up",
"created_at": "2020-12-31T16:10:34.000000Z",
"updated_at": "2020-12-31T16:10:34.000000Z"
}
     ]
```
### /api/search?search=
- Search for a specific App
- Example
```
{
"id": 55,
"name": "American Muscle Car Race",
"category": "AUTO_AND_VEHICLES",
"rating": "3.9",
"reviews": "129",
"size": "35M",
"installs": "100,000+",
"type": "Free",
"price": "0",
"content_range": "Everyone",
"genres": "Auto & Vehicles",
"last_update": "July 26, 2018",
"current_version": "3",
"android_version": "4.1 and up",
"created_at": "2020-12-31T16:10:34.000000Z",
"updated_at": "2020-12-31T16:10:34.000000Z"
}
     ]
```
 result is shown for ``` American Muscle Car Race ```