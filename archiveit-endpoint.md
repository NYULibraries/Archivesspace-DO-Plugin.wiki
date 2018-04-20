**Get Archive-It Summary**
----
  Returns json data about a digital objects belonging to an archivesspace resource.

* **URL**

  /plugins/composers/archiveit

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `resource_id=[String]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{}`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ }`
