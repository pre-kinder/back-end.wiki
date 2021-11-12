## Forecast Endpoint

* Forecast Index Endpoint: `get /api/v1/forecast/`

  * Response will return the forecast for the next 3 days:
    ```json
          {
            "data":
             [
              {
              "id": "nil",
              "type": "forecast",
              "attributes":
                { "avg_temp": "50.2",
                  "daily_icon": "//cdn.weatherapi.com/weather/64x64/day/113.png",
                  "description": "Sunny",
                  "date": "2021-11-10",
                  "daily_will_it_rain": "0",
                  "daily_will_it_snow": "0",
                  "daily_chance_of_rain": "0",
                  "daily_chance_of_snow": "0"
                  }
               },
               {
                "id": "nil",
                "type": "forecast",
                "attributes":
                 {
                   "avg_temp": "48.2",
                   "daily_icon": "//cdn.weatherapi.com/weather/64x64/day/113.png",
                   "description": "Sunny",
                   "date": "2021-11-11",
                   "daily_will_it_rain": "0",
                   "daily_will_it_snow": "0",
                   "daily_chance_of_rain": "0",
                   "daily_chance_of_snow": "0"}},
               {
                 "id": "nil",
                 "type": "forecast",
                 "attributes":
                 {
                   "avg_temp": "42.9",
                   "daily_icon": "//cdn.weatherapi.com/weather/64x64/day/113.png",
                   "description": "Sunny",
                   "date": "2021-11-12",
                   "daily_will_it_rain": "0",
                   "daily_chance_of_rain": "0",
                   "daily_chance_of_snow": "0"}
                  }
               ]
          }



    ```
***


## Holiday Endpoint

* Holidays Index Endpoint: `get /api/v1/holidays/`

  * Response will provide the next 3 upcoming holidays in the US:
   ```json 
     {  
        "data": [
             {
                 "id": "20211111",
                 "type": "holiday",
                 "attributes": {
                     "date": "2021-11-11",
                     "local_name": "Veterans Day",
                     "name": "Veterans Day"
                 }
             },
             {
                 "id": "20211125",
                 "type": "holiday",
                 "attributes": {
                     "date": "2021-11-25",
                     "local_name": "Thanksgiving Day",
                     "name": "Thanksgiving Day"
                 }
             },
             {
                 "id": "20211224",
                 "type": "holiday",
                 "attributes": {
                     "date": "2021-12-24",
                     "local_name": "Christmas Day",
                     "name": "Christmas Day"
                 }
             }
          ] 
       }
     ```

## Parent Endpoints

* Parent Index Endpoint: `get /api/v1/parents/`

  * Response:
     ```json
          {
            "data":
            [
              {
                "id": "403",
                "type": "parent",
                "attributes":
               {
                 "first_name": "Letisha",
                 "last_name": "Boyle",
                 "email": "cecilia@mcdermott.com",
                 "address": "Apt. 831 134 Gita Via, Crooksshire, AZ 56872",
                 "phone_number": "102-413-3407",
                 "google_image_url": "https://robohash.org/ipsavoluptasrerum.png?size=300x300&set=set1",
                 "google_id": "0gg597w9mxf2n73p1dlp8"
                }
               },
             {
               "id": "404",
               "type": "parent",
               "attributes": 
               {
                 "first_name": "Setsuko",
                 "last_name": "Roob",
                 "email": "marcellus_cummerata@gusikowski.name",
                 "address": "985 Konopelski Lodge, South Kimport, MA 02272",
                 "phone_number": "1-243-316-9029",
                 "google_image_url": "https://robohash.org/quaeratminuset.png?size=300x300&set=set1",
                 "google_id": "473g4npyj4b6axasxzl4b"}
               },
             {
                "id": "427",
                "type": "parent",
                "attributes": 
                {
                  "first_name": "Brendan",
                  "last_name": "Skiles",
                  "email": "tyron@stroman.biz",
                  "address": "Suite 374 918 Davis Fort, Bertramton, VA 25286-1048",
                  "phone_number": "1-290-736-4222",
                  "google_image_url": "https://robohash.org/doloribusquoeos.png&size=300x300&set=set1",
                  "google_id": "ni3n6rqlzv5ernjbfbni4"
                }
              }
            ]
          }
     ```

* Parent Show Endpoint: `get /api/v1/parents/:id`
  
  * Need: `:id` in the URI

  * Response:
     ```json
          {
            "data":
            {
              "id": "480",
              "type": "parent",
              "attributes": 
              {
                "first_name": "Rupert",
                "last_name": "Volkman",
                "email": "marc.kris@kreiger.co",
                "address": "32537 Keebler Drive, Marcelinofort, IN 78447-2671",
                "phone_number": "1-742-947-4664",
                "google_image_url": "https://robohash.org/innonnon.png?size=300x300&set=set1",
                "google_id": "lm9cafteyhh1bij1kz2z5"
              }
            }
          }
     ```

* Parent Create Endpoint: `post /api/v1/parents`

  * Need: The following params:
    ```json
         {
           "first_name": "parent.first_name",
           "last_name": "parent.last_name",
           "email": "parent.email",
           "address": "parent.address",
           "phone_number": "parent.phone_number",
           "google_image_url": "parent.google_image_url",
           "google_id": "parent.google_id"
         }
    ```

  * Sample Response:
     ```json
          {
            "data": 
            {
              "id": "582",
              "type": "parent",
              "attributes": 
              {
                "first_name": "Jeri",
                "last_name": "Schultz",
                "email": "lavelle@rippin-bergstrom.info",
                "address": "Suite 291 58029 Tana Ranch, Port Avery, WV 92451-5546",
                "phone_number": "224.411.7737",
                "google_image_url": "https://robohash.org/veritatisutqui.png?size=300x300&set=set1",
                "google_id": "ly9jx6rmy9kl2frju2eh5"
              }
            }
          }
     ```
* Parent Update Endpoint: `post /api/v1/parents/:id/`

  * Need: The `:id` in the URI as well as params sent with any changes desired:
     ```json
         {
           "first_name": "parent.first_name",
           "last_name": "parent.last_name",
           "email": "parent.email",
           "address": "parent.address",
           "phone_number": "parent.phone_number",
           "google_image_url": "parent.google_image_url",
           "google_id": "parent.google_id"
         }
     ```

  * Response: 
     ```json
          {
            "data":
            {
              "id": "parent.id",
              "type": "parent",
              "attributes": 
              {
                "first_name": "parent.first_name",
                "last_name": "parent.last_name",
                "email": "parent.email",
                "address": "parent.address",
                "phone_number": "parent.phone_number",
                "google_image_url": "parent.google_image_url",
                "google_id": "parent.google_id"
              }
            }
          }
     ```
* Parent Destroy Endpoint: `delete /api/v1/parents/:id`

  * Need: Just the `:director_id` and `:id` in the uri

  * Response: Response will not return anything in the body, only a `204` for the status code

## Classroom Endpoints

* Classroom Show Endpoint: `get /api/v1/classrooms/:classroom_id`

  * Need: `:classroom_id` in the URI

  * Response:
     ```json
         {
           "data": {
             "id": "classroom.id",
             "type": "classroom",
             "attributes": {
               "name": "classroom.name",
             }
           }
         }
     ```
* Classroom Create Endpoint: `post /api/v1/classrooms/`

  * Need: The following param:
    ```json
         {
           "name": "classroom.name"
         }
    ```

  * Response:
    ```json
    {
      "data": {
        "id": ":classroom.id",
        "type": "classroom",
        "attributes": {
          "name": "classroom.name",
        }
      }
    }
    ```

## Teachers Endpoints
* Teachers Index Endpoint: `get /api/v1/teachers/`

  * Response:
     ```json
          {
            "data":
            [
              {
                "id": "403",
                "type": "teacher",
                "attributes":
               {
                 "first_name": "teacher.first_name",
                 "last_name": "teacher.last_name",
                 "email": "teacher.email",
                 "address": "teacher.address",
                 "phone_number": "teacher.phone_number",
                 "google_image_url": "teacher.google_image_url",
                 "google_id": "teacher.google_id"
                }
               },
             {
               "id": "404",
               "type": "teacher",
               "attributes": 
               {
                 "first_name": "Setsuko",
                 "last_name": "Roob",
                 "email": "marcellus_cummerata@gusikowski.name",
                 "address": "985 Konopelski Lodge, South Kimport, MA 02272",
                 "phone_number": "1-243-316-9029",
                 "google_image_url": "https://robohash.org/quaeratminuset.png?size=300x300&set=set1",
                 "google_id": "473g4npyj4b6axasxzl4b"}
               },
             {
                "id": "427",
                "type": "teacher",
                "attributes": 
                {
                  "first_name": "Brendan",
                  "last_name": "Skiles",
                  "email": "tyron@stroman.biz",
                  "address": "Suite 374 918 Davis Fort, Bertramton, VA 25286-1048",
                  "phone_number": "1-290-736-4222",
                  "google_image_url": "https://robohash.org/doloribusquoeos.png&size=300x300&set=set1",
                  "google_id": "ni3n6rqlzv5ernjbfbni4"
                }
              }
            ]
          }
     ```

* Teacher Show Endpoint: `get /api/v1/teachers/:id`
  
  * Need: `:id` in the URI

  * Response:
     ```json
          {
            "data":
            {
              "id": "480",
              "type": "teacher",
              "attributes": 
              {
                "first_name": "Rupert",
                "last_name": "Volkman",
                "email": "marc.kris@kreiger.co",
                "address": "32537 Keebler Drive, Marcelinofort, IN 78447-2671",
                "phone_number": "1-742-947-4664",
                "google_image_url": "https://robohash.org/innonnon.png?size=300x300&set=set1",
                "google_id": "lm9cafteyhh1bij1kz2z5"
              }
            }
          }
     ```

* Teacher Create Endpoint: `post /api/v1/teachers`

  * Need: The following params:
    ```json
         {
           "first_name": "teacher.first_name",
           "last_name": "teacher.last_name",
           "email": "teacher.email",
           "address": "teacher.address",
           "phone_number": "teacher.phone_number",
           "google_image_url": "teacher.google_image_url",
           "google_id": "teacher.google_id"
         }
    ```

  * Sample Response:
     ```json
          {
            "data": 
            {
              "id": "582",
              "type": "teacher",
              "attributes": 
              {
                "first_name": "Jeri",
                "last_name": "Schultz",
                "email": "lavelle@rippin-bergstrom.info",
                "address": "Suite 291 58029 Tana Ranch, Port Avery, WV 92451-5546",
                "phone_number": "224.411.7737",
                "google_image_url": "https://robohash.org/veritatisutqui.png?size=300x300&set=set1",
                "google_id": "ly9jx6rmy9kl2frju2eh5"
              }
            }
          }
     ```
* Teacher Update Endpoint: `post /api/v1/teachers/:id/`

  * Need: The `:id` in the URI as well as params sent with any changes desired:
     ```json
         {
           "first_name": "teacher.first_name",
           "last_name": "teacher.last_name",
           "email": "teacher.email",
           "address": "teacher.address",
           "phone_number": "teacher.phone_number",
           "google_image_url": "teacher.google_image_url",
           "google_id": "teacher.google_id"
         }
     ```

  * Response: 
     ```json
          {
            "data":
            {
              "id": "teacher.id",
              "type": "teacher",
              "attributes": 
              {
                "first_name": "teacher.first_name",
                "last_name": "teacher.last_name",
                "email": "teacher.email",
                "address": "teacher.address",
                "phone_number": "teacher.phone_number",
                "google_image_url": "teacher.google_image_url",
                "google_id": "teacher.google_id"
              }
            }

* Parent Destroy Endpoint: `delete /api/v1/parents/:id`

  * Need: Just the `:director_id` and `:id` in the uri

  * Response: Response will not return anything in the body, only a `204` for the status code

## Error Handling

* If making any endpoint call for a record that does not exist (example: `get ` when a class with id of `5` does not exist), the following will always be returned as a JSON object:
  ```json
  {
    "errors": "Unable to find record"
  }
  ```
  Status code for the above response will always be a `404`

***

***
