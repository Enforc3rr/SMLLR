![logo](./OtherStuff/Logo.jpg)

# SmllR and ShareBin

SmllR shortens long URLs. ShareBin lets you share text documents, written in Markdown, through a short link. Both run as separate services and get their short keys from a shared key generation service.

## Tech stack

- **Front end:** React, Bootstrap
- **Back end:** Node.js (Express), Java (Spring Boot)
- **Databases:** MySQL, MongoDB, Redis

I chose MySQL as the main database for SmllR and ShareBin because I planned to add a user service and a dashboard for each user's links and documents. I haven't had time to build those yet.

## Diagrams

### System design

![System design](./OtherStuff/SystemDesign.jpeg)

### Data flow

![Data flow diagram](./OtherStuff/DFD-SMllr.jpeg)

## How the services work

### Key generation service (Node.js, Express)

- Generates the unique keys that SmllR and ShareBin assign to their content. Every minute it creates a new hex key with Node's built-in crypto module and stores it in MongoDB.
- Keeps a batch of up to 16 keys ready in Redis. When fewer than 5 are left, it fetches unused keys from MongoDB and marks them as used.
- Serving keys from Redis cut the time to get one to about a tenth of what it took from MongoDB.

### SmllR service (Java, Spring Boot)

- Shortens a URL by asking the key generation service for a key and storing the pair in MySQL.
- Copies a link to Redis on its fifth click, so popular links load faster: about a sixth of the response time without Redis. Clicks on a cached link are counted asynchronously.
- Deletes a link after about 10 clicks and marks its key as unused again.

### ShareBin service (Java, Spring Boot)

- Saves documents written in Markdown. Like SmllR, it asks the key generation service for a key and assigns it to the document.
- Deletes a document after about 10 views and frees its key.

## Response time
### Key generation service  

![KeyGen](./OtherStuff/KeyGenRes.JPG)

### SmllR service  

Before the link is saved to Redis:  
![smllrB](./OtherStuff/SmllR-ResBefore.JPG)

After the link is saved to Redis: 
![smllrA](./OtherStuff/SmllR-ResAfter.JPG)

## Endpoints

### Key generation service

- `GET localhost:8000/key/getKeys`
- `POST localhost:8000/key/updateStatus` (`application/json`)

### ShareBin service

- `POST localhost:8081/sharebin/create` (`multipart/form-data`)
- `GET localhost:8081/sharebin/get/:key`

### SmllR service

- `POST localhost:8080/url/add` (`application/json`)
- `GET localhost:8080/url/:key`

## Models

### Key
```
  key : String ,
  isBeingUsed : Boolean
```

### SmllR
```
{
  shortenUrlPart : String ,
  mainUrl : String ,
  creationDate : Date, 
  numberOfClicks : int
}
```

### ShareBin
```
{
    shareBinKey : String ,
    shareBinTitle : String ,
    shareBinCode : String ,
    numberOfClicks : int
}
```

## Demo
![working](./OtherStuff/WorkingVid.gif)

## Screenshots

### SmllR (desktop)
![SmllR](./OtherStuff/SmllR1.png)

### SmllR (mobile)
![SmllR](./OtherStuff/SmllR2.png)

### ShareBin (desktop)
![ShareBin](./OtherStuff/ShareBin1.png)

### ShareBin (desktop)
![ShareBin](./OtherStuff/ShareBin2.png)

### ShareBin (mobile)
![ShareBin](./OtherStuff/ShareBin2.2.png)

### ShareBin (mobile)
![ShareBin](./OtherStuff/ShareBin1.1.png)
