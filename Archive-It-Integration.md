The Archivesspace-DO-Plugin includes an endpoint designed for integration with Archive-It. The endpoint generates a json response that provides the title, number of digital objects, and a link to provide a user with more information about a collection for a resource in Archivesspace. The URL can be used to create a link between a resource in Archivesspace and a see URL that has been archived in Archive-It.

**1. Install the plugin**

following the instructions at: https://github.com/NYULibraries/Archivesspace-DO-Plugin/blob/master/README.md

**2. Get an archive-it URL for a collection**  

The archiveit endpoint works by passing the a repository id and resource_id parameter as part of the url of the endpoint. The parameter needs to be constructed by delimiting the resource identifiers of a resource with '.'. For example, a URL for a resource in ArchivesSpace in repository 2 with resource identifiers 'MSS' '460', to get the archivit response would be constructed as:

> http://demo.nyu.edu:8089/plugins/nyudo/repositories/2/archiveit/mss.460

This endpoint will provide a json response that consists of a title, extent and display_url that Archive-It will format and display in the a seed's page in the service. 

> {
> "title":"Adele Fournet Papers on the Bit Rosie Web Series",
> "extent":"33 Digital Objects",
> "display_url":"http://demo.nyu.edu:8089/plugins/nyudo/repositories/2/summary/mss.460&format"
> }


**3. Record the link in Archive-It** 

In the Archive-It metadata set for a seed, record the the archiveit endpoint URL for the resource that the seed is collected as part of. 

![](https://raw.githubusercontent.com/dmnyu/composers-docs-images/master/ArchiveItRAM3.png)

**4. Verify the URL in Archive-It**

The Archive-It metadata form provides a verify function that will check that the url is accessible and responding with a valid json response. 

![](https://raw.githubusercontent.com/dmnyu/composers-docs-images/master/ArchiveItValid.png)

**5. Confirm integration**

The Archive-It metadata for the seed should be dynamically populated through a call to the plugin's archiveit endpoint.

![](https://github.com/dmnyu/composers-docs-images/blob/master/ArchiveItDisplay.png)
