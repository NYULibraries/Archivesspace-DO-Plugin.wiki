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

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ }`
 
* **Error Response:**

  * **Code:** 400 NOT FOUND <br />
    **Content:** `{}`

  OR

  * **Code:** 403 UNAUTHORIZED <br />
    **Content:** `{ }`

**Example Response**

{<br />"title":"Adele Fournet Papers on the Bit Rosie Web Series",<br />"extent":"33 Digital Objects",<br />"display_url":"http://example.com:8089/plugins/composers/summary?resource_id=MSS.460&format=html"<br />}