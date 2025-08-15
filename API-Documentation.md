If case of errors, or if unspecified the response format is always ```{"message": <message>}``` where message describes what happened or what error occurred

# Canteen
- **POST** /notify/?time=\<time>
    - Send menu to all users with notifications enabled at <time>
    - Sent automatically by the Updater service
    - No response body
- **POST** /update
    - Fetch the menu for the following weeks
    - Sent automatically by the Updater service
    - No response body
- **POST** /\<id>/notification/ *body* `{"time":<time>}`
    - Sets the notification time for the user at <time>
    - If <time> is "disable" this disables menu notifications for the user

- **GET**/menu/lunch?date=\<date> /menu/dinner?date=\<date>
    - Returns either the lunch or dinner menu for the date specified as markdown
    - response format: ```{"menu": <makrdown formatted string>, "date": <iso8601 string>}```

# Exams
- **POST**/update
    - Fetch all exams for the following sessions
    - Sent automatically by the Updater service
    - No response body
- /exams/search?query=\<query>&page=\<page>
    - Searches all future exams matching the \<query> in either course or professor name
    - If the response is too large, it will be paginated, further pages can be accessed by using the <page> query param
    - Response format: 

```    {
        "exams": [
                {
                "exam_id": <id>
                "faculty": <str>
                "name": <str>
                "date": <str>
                "registration_start": <iso8601 string>
                "registration_end": <str>
                "partition": <str>
                "link": <str>
                "professors": <str>
                "is_oral": <bool>
                "is_partial": <bool>
                },
            ...
            ],
        "n_items": <int>,
        "n_pages": <int>,
        "page": <int>,
    }
```
- **GET** /exams/user/\<id>?page=\<page>
    - Gets exams the user <id> is subscribed to 
    - Exact same format as for the previous endpoint

- **POST** /exams/user/\<id> *json* `{"courses": [ <id>, ...]}`
    - Subscribes the user to a list of courses in the id


# Lectures
- **POST** /notify/?time=\<time>
    - Send lectures to all users with notifications enabled at <time>
    - Sent automatically by the Updater service
    - No response body
- **POST** /update
    - Fetch the lectures for the following weeks
    - Sent automatically by the Updater service
    - No response body
- **POST** /\<id>/notification/ *body* `{"time":<time>}`
    - Sets the notification time for the user at <time>
    - If <time> is "disable" this disables lecture notifications for the user
- **POST** /lectures/\<id> *json* `{"token": <token>}`
   - Sync lectures with UniTrentoApp
   - The token passed in the json body is the one you get by exporting the calendar in the app

- **GET** /lectures/\<id>/next
   - 
- **GET** /lectures/\<id>?date=\<date>
   - ? date

# Maps
- /maps/<building_id>/<room_id>
- /maps/multi
   - ? rooms[]

# Rooms
- /rooms/<building_id>
- /rooms/<building_id>/<room>

# Transit
- /<route_id>/<sequence>