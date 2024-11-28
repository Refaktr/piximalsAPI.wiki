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

