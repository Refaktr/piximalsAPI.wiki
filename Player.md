# Player

## Account
`GET`

`/account`

Returns
- UserId
- Username
- Currency (The amount of money you have)
- role (Basic or Admin)
- level (Not currently Implemented)
- Experience (Not Currently Implemented)
- health
- location (Your current location)

## Change Location
This will move you to a new location which is useful for finding different Piximals

`PUT`

`/location`

```json 
{
  "locationId": 1
}
```

## Inventory
`GET`

`/inventory`

Returns
- inventory
  - items
    - id
    - quantity
    - item
      - id
      - name
      - effects
      - buyPrice
      - sellPrice

## Menagerie
`Get`

`/menagerie`

Return
- id
- name
- type
- status
- species
- rarity
- URL
- abilities
- hp
- ap

`POST`

`/menagerie`

```json
{
  "id": 123,
  "status": "IN_PARTY"
}
```


## Add to Inventory
`POST`

`/inventory/add`

```json
{
  "itemId": 1,
  "quantity": 1
}
```

## Starter
`GET`

`/starter`

Returns Monsters with abilities

`POST`

`/starter`





