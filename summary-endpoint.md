* **function**

  Returns json data about a digital objects belonging to an archivesspace resource.

* **URL**

  /plugins/nyudo/repositories/repo_id/summary/:resource_id

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `repo_id=[String]`,`resource_id=[String]`

* **Data Params**

  None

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

  OR

  * **Code:** 412 PRECONDITION FAILED <br />
    {<br/>
    "code": "SESSION_GONE",<br/>
    "error": "No session found for $SESSION_KEY"<br/>}<br/>

** example response ** 

{<br/>"version":"0.0.1",<br/>"resource_identifier":"MSS.460",<br/>"resource_title":"Adele Fournet Papers on the Bit Rosie Web Series",<br/>"ead_location":"http://dlib.nyu.edu/findingaids/html/fales/mss_460",<br/>"scopecontent":"The Adele Fournet Papers on the Bit Rosie Web Series documents the work of Fournet in creating her web series, Bit Rosie, about female music producers. The collection contains 33 video recordings recorded by Fournet; an archived copy of bitrosie.com, the website on which the series was published; and two spreadsheets created by Fournet with information about each producer. The video recordings include full-length and edited interviews with and performances by 11 of the 12 female music producers featured on bitrosie.com. The producers represented in the collection are Klara Andersson, Orieta Chrem, Julie Covello, Friederike Jäger, Julie Kathryn, Minami Kato, K. Marie Kim, Dion McKenzie, Franziska Plückhan, Pauchi Sasaki, and Gisela Fullá Silvestre. The interviews include discussions of the type of music the women create and produce, their creative influences and processes, and their feelings about being women in a male-dominated field. The interviews were conducted in New York, Germany, and Peru. The website includes brief biographies, edited interviews, and video recordings of performances for 12 female music producers. The spreadsheets include information about the producers, including the type of music they create, the hardware and software they use to create the music, and where they live and work.","bioghist":"Bit Rosie is a web series about female music producers directed, produced, and edited by Adele Fournet between 2015 and 2016. The project sought to highlight the work of women creating electronic music and to disseminate their work. Fournet conducted 12 interviews with women working with music technology as producers, DJs, and engineers, both individually and in collaboration with other women. The interviews were conducted between 2015 and 2016 in New York, Germany, and Peru.",<br/>"digital_objects":[{"component_id":"cuid5743","title":"Andersson, Klara -- Edited interview","parent_id":1476,"date":"2016","extent":"3.95 Gigabytes in 1 video file.","phystech":null,"restrictions_apply":false}, etc. ]
