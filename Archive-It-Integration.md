The Archivesspace-DO-Plugin includes an endpoint designed for integration with Archive-It. The endpoint generates a json response that provides the title, number of digital objects, and a link to provide a user with more information about a collection for a resource in Archivesspace. 

**1.** Install the plugin, following the instructions at: https://github.com/NYULibraries/Archivesspace-DO-Plugin/blob/master/README.md

**2.** Get the URL for a collection 

The /composers/plugins/archiveit endpoint works by passing the 'resource_id' parameter to the enpoint. The parameter needs to be constructed by delimiting the resource identifiers 

http://demo.nyu.edu:8089/plugins/composers/archiveit?resource_id=mss.460  

![](https://raw.githubusercontent.com/dmnyu/composers-docs-images/master/ArchiveItRam.png)
![](https://raw.githubusercontent.com/dmnyu/composers-docs-images/master/ArchiveItValid.png)
![](https://raw.githubusercontent.com/dmnyu/composers-docs-images/master/ArchiveItRAM2.png)
