**Query External API**
----
  Request with the params needed for a particular API. Have an API identifier in the message body. For example: "api-reddit,askreddit" is the message sent for the reddit API for the subreddit

* **URL**

  `/v1/query-api/`

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `phone=[E.164 formatted phone number. For example +16477777777]` <br />
   `FromCountry=[country of phone number]` <br />
   `FromCity=[city of phone number]` <br />
   `FromState=[state or province of phone number]` <br />
   `Body=[SMS Message]` <br />

   **Optional:**
   `None`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** <br />
```
{ 
    pieces : [integer],
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

* **Notes:**
