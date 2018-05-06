# List of Geo Entities
- Countries
- States
- Cities
- Streets
- Districts (for base city)

# Geo entities form rules 
### Required
- Entity must contain key (unique Id) 4 symbols (letters or/and digits)
- Entity has parent relations (Example Street -> City -> State -> Country) by parent Id

### New entity can`t be created if target key already existed
- Error if key existed
- Application has api for receiving list of free keys for target Entity name 

### Entity can`t be deleted if it has child records 
- Error if user try to delete entity with child records (List of child records: Entities, Addresses)
- User can get list if child records

### Change Entity data 
- User can change entity data (edit all fields except of key(Id))
- All change actions recorded to Log 

# Geo Entities search
- Use advanced search for Entity names




