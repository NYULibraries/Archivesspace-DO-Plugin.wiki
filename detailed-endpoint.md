**GET /plugins/composers/archiveit**

* **function**

  Returns json data about a digital object and it's parent archival_object.

* **URL**

  /plugins/nyudo/repositories/:repo_id/detailed/:component_id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `repo_id=[String]`,`component_id=[String]`

* **Data Params**

  None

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


**example response**

{<br/>"archival_object":<br/>{"component_id":"cuid6179",<br/>"title":"Berets of Mary Jean Place",<br/>"file_uris":["FA_MSS_516_ER_2"],<br/>"parent_id":null,<br/>"resource_identifier":"MSS.516",<br/>"resource_title":"Adele Fournet Papers",<br/>"ead_location":"http://dlib.nyu.edu/findingaids/html/fales/mss_516",<br/>"do_identifier":"ee254fe5-0100-4a6d-bf84-c24ddf938f89",<br/>"date":"2017",<br/>"extent":"99.04 Megabytes in in 1 video file.",<br/>"phystech":[],<br/>"item_scopecontent":[],<br/>"restrictions_apply":true,<br/>"accessrestrict":["Video recordings are available for streaming with password authentication from NYU Libraries for researchers with prior approval based on the 2016 agreement with the donor."],<br/>"userestrict":[],<br/>"rights_statements":[],<br/>"agents":[]},<br/>"parent_object":null,<br/>"request_url":"https://aeon.library.nyu.edu/aeonauth/aeon.dll?Action=10&Form=31&Value=http://dlib.nyu.edu/findingaids/ead/fales/mss_516.xml&view=xml" <br/>}
