# Canteen
- /notify/<time>
    - #POST
- /update
    - #POST
- /<id>/notification/<time>
    - #POST
    - #TODO: CHANGE TO QUERY

- /menu/<lunch or dinner>
    - ? date

# Exams
- /update
    - #POST
- /exams/search
    - ? query
    - ? page
- /exams/user/<id>
    - ? page
- /exams/user/<id>
    - #POST
    - json courses


# Lectures
- /notify/<time>
   - #POST
- /update
   - #POST
- /<id>/notification/<time>
   - #POST
   - #TODO: CHANGE TO QUERY
- /lectures/<id>
   - #POST
   - ? token
- /lectures/<id>/next
- /lectures/<id>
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