
# Chatroom endpoints (HTTPS/REST):

---

### Create a new chatroom:
### `POST /api/chatroom/new`

**Authentication required for this endpoint**

This endpoint is used to create new chatrooms. You submit the room name and an optional description and if successful you will get back a chatroom object.

**Request Schema:**

<img src="https://raw.githubusercontent.com/Untitled-Chat-App/Backend/main/docs/images/new_chatroom_schema.jpg" alt="drawing" width="690" height="auto"/>

Rooms names can contain spaces but are limited to 32 characters.  
Room descriptions are optional and don't have a limit as of now

**Request**  
```bash
curl -X 'POST' \
  'https://chatapi.fusionsid.xyz/api/chatroom/new' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "room_name": "Test Room",
  "room_description": "place to talk about how bad this code is"
}'
```
 
**Example successful response:**

if successful you will get a room object. Here is an example:

```json
{
  "room_id": 326887006,
  "room_name": "Test Room",
  "created_at": 1659323848,
  "room_description": "place to talk about how bad this code is"
}
```

### Errors

**Unsuccessful Response:**

If room with the exact same name is found you will get a response like this:

```json
// Status code: 409
{
  "detail": "Room already exists"
}
```

Note: Since i'm using IDs for rooms i might turn this check off later.

### Try the endpoint out here: [Link](https://chatapi.fusionsid.xyz/docs#/Chatrooms/create_new_chatroom_api_chatroom_new_post)

---

### Get a chatroom by its ID:
### `GET /api/chatroom/{room_id}`

**Authentication required for this endpoint**

This endpoint is for getting a chatroom by its room id.  
This is useful to get quick info on a room so that you cant get the name and description.  
No two rooms have the same id so you will get the room, if you don't get it that means you (had a skill issue and) wrote the id wrong


**Request Schema:**

<img src="https://raw.githubusercontent.com/Untitled-Chat-App/Backend/main/docs/images/get_room_by_id_schema.jpg" alt="drawing" width="690" height="auto"/>

**Request**  
```bash
curl -X 'GET' \
  'https://chatapi.fusionsid.xyz/api/chatroom/{room_id}' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer <access token>'
```
 
You must include the room id to search for in the path  
Not data needs to be sent.

**Example successful response:**

If successful you will get a room object json response.

```json
{
  "room_id": integer,
  "room_name": "string",
  "created_at": integer,
  "room_description": "string"
}
```

The created at attribute is the UTC unix timestamp of when the room was created. See the room object section for more info.

### Errors

**Unsuccessful Response:**

If there is no room by that id you will get an error like this:

```json
{
  "detail": "Room with this id doesnt exists", 
  "id_provided": integer // the room id you provided
}
```


### Try the endpoint out here: [Link](https://chatapi.fusionsid.xyz/docs#/Chatrooms/get_room_by_id_api_chatroom__room_id__get)
