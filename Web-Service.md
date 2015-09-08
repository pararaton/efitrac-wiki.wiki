==========
Intro
==========

Bagian ini akan menjelaskan web service / API yang di support oleh Efitrac

``Create``
----------
``Request``
```JSON
{
  "uid": "2",
  "pwd": "test1190",
  "data": [
    {
      "transmit_id": "f555f2ae-adb7-4a46-a33f-85d74b2c6b9c",
      "cmd": "execute_kw",
      "method": "create",
      "model": "hotel.country",
      "values": [
        {
          "id": "-1",
          "code": "NK5",
          "name": "North Korea"
        },
        {
          "id": "-2",
          "code": "SDN5",
          "name": "Sudan"
        }
      ]
    }
  ]
}
```
``Reponse Success``
```JSON
{
  "result": [
    {
      "result": [
        {
          "__status": "success",
          "__dummy_id": "-1",
          "id": 17
        }
      ]
    }
  ]
}
```
``Reponse Failed``
```JSON
{
  "result": [
    {
      "result": [
        {
          "__status": "error",
          "__message": "failed to process (com.mysql.jdbc.exceptions.jdbc4.MySQLIntegrityConstraintViolationException: Duplicate entry 'NK8' for key 'hotel_country_UNIQUE_COUNTRY_CODE'):{\"id\":\"-1\",\"code\":\"NK8\",\"name\":\"North Korea\"}"
        },
        {
          "__status": "error",
          "__message": "failed to process (com.mysql.jdbc.exceptions.jdbc4.MySQLIntegrityConstraintViolationException: Duplicate entry 'SDN8' for key 'hotel_country_UNIQUE_COUNTRY_CODE'):{\"id\":\"-2\",\"code\":\"SDN8\",\"name\":\"Sudan\"}"
        }
      ]
    }
  ]
}
```
``Search``
----------
``Request``
```JSON
{
  "uid": "2",
  "pwd": "test1190",
  "data": [
    {
      "transmit_id": "4257253e-a2d3-46b1-a832-2d2461d1a4af",
      "cmd": "execute_kw",
      "method": "search",
      "model": "hotel.country",
      "domain": "['|', ('code' ,'=', 'NK'), ('code' ,'=', 'SDN')]",
      "search_param": {
        "limit": 100
      }
    }
  ]
}
```
``Reponse``
```JSON
{
  "result": [
    {
      "result": [
        13,
        14
      ],
      "transmit_id": "4257253e-a2d3-46b1-a832-2d2461d1a4af",
      "cmd": "execute_kw",
      "method": "search",
      "model": "hotel.country"
    }
  ]
}
```