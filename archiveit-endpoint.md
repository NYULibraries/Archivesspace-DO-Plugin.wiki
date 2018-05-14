* **function**

  Returns json data with basic information about a resource for integration with the Archive-It service.

* **URL**

  /plugins/composers/repositories/:repo_id/archiveit/:resource_id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
   `repo_id=[String]`
   `resource_id=[String]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ $RESPONSE }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `<h1>Not Found</h1>`

  OR

  * **Code:** 403 FORBIDDEN <br />
    **Content:** `{ <br />
    "error": "Access denied" <br />
}`

**Example Response**

{<br />"title":"Adele Fournet Papers on the Bit Rosie Web Series",<br />"extent":"33 Digital Objects",<br />"display_url":"http://example.com:8089/plugins/nyudo/repositories/2/summary/mss.460"<br />}