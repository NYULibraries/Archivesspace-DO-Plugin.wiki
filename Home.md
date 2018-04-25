# NYU Archivesspace DO Plugin
***


This is an ArchivesSpace plugin that extends the ArchivesSpace API to allow real time Digital Object look ups.

This plugin was developed against ArchivesSpace v1.5.1 by [Hudson Molonglo](https://github.com/hudmol/composers) for New York University with generous funding from the Mellon Foundation.

**How to Install**

1. Download latest release at: https://github.com/NYULibraries/Archivesspace-DO-Plugin/releases 

2. Uncompress and install the plugin in your archivesspace plugins directory

3. Enable the plugin by editing the file in config/config.rb: AppConfig[:plugins] = ['some_exisiting plugin', 'composers']

4. Add a proxy for your backend url in config/config.rb: AppConfig[:backend_proxy_url] = "http://example.com:8089"

**Archive-It.org Integration**

The plugin contains an endpoint to support integration with Archive-It.org. More information can be found here: https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/Archive-It-Integration

**Endpoint Summary**


The Archivesspace DO plugin adds three GET endpoints to the 

[GET /plugins/composers/archiveit](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/archiveit-endpoint)

[GET /plugins/composers/summary](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/summary-endpoint)

[GET /plugins/composers/detailed](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/detailed-endpoint)

**Demo Application**

It is strongly advised to not have external applications make calls directly to the ArchivesSpace API. A demo application that consumes and display information with data from the API is available at: [https://github.com/NYULibraries/Composers-API-Demo](https://github.com/NYULibraries/Composers-API-Demo)