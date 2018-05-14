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
    **Content:** `{ }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{}`

  OR

  * **Code:** 403 UNAUTHORIZED <br />
    **Content:** `{ }`

  OR

  * **Code:** 412 SESSION GONE <br />
    **Content:** `{ }


**Example Response**

{<br />"title":"Adele Fournet Papers on the Bit Rosie Web Series",<br />"extent":"33 Digital Objects",<br />"display_url":"http://example.com:8089/plugins/nyudo/repositories/2/summary/mss.460"<br />}