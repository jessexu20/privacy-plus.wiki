
***
Welcome to the privacy-plus wiki!
# Features selection
1. [GooglePlus](#GooglePlus)
2. [Facebook](#Facebook)

## GooglePlus
| userID                                                                                                                                  | displayName | name   | name.formatted | name.familyName | name.givenName | name.middleName | birthday | gender | url    | image  | image.url | aboutMe | relationshipStatus | organizations[] | placesLived[] | isPlusUser | circleByCount | verified | language | ageRange.min | ageRage.max | emails[] | occupation | skills |
|-----------------------------------------------------------------------------------------------------------------------------------------|-------------|--------|----------------|-----------------|----------------|-----------------|----------|--------|--------|--------|-----------|---------|--------------------|-----------------|---------------|------------|---------------|----------|----------|--------------|-------------|----------|------------|--------|
| string                                                                                                                                  | string      | string | string         | string          | string         | string          | string   | string | string | object | string    | string  | string             | list            | list          | boolean    | integer       | boolean  | string   | integer      | integer     | list     | string     | string |
| People rescource page:                                                                                                                  |             |        |                |                 |                |                 |          |        |        |        |           |         |                    |                 |               |            |               |          |          |              |             |          |            |        |
| https://developers.google.com/+/web/api/rest/latest/people#resource                                                                     |             |        |                |                 |                |                 |          |        |        |        |           |         |                    |                 |               |            |               |          |          |              |             |          |            |        |
| organizations, emails and placeLived are lists, thus there maybe multiple records, I am not sure for current now we should include them |             |        |                |                 |                |                 |          |        |        |        |           |         |                    |                 |               |            |               |          |          |              |             |          |            |        |
## Facebook

