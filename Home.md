# NYU Archivesspace DO Plugin
***


This is an ArchivesSpace plugin that extends the ArchivesSpace API to allow real time Digital Object look ups.

This plugin was developed against ArchivesSpace v1.5.1 by [Hudson Molonglo](https://github.com/hudmol/composers) for New York University with generous funding from the Mellon Foundation.

**How to Install**

1. Download latest release at: https://github.com/NYULibraries/Archivesspace-DO-Plugin/releases 

2. Uncompress the directory and copy to your archivesspace plugins directory, with the name 'nyudo'

3. Enable the plugin by editing the file in config/config.rb: AppConfig[:plugins] = ['some_exisiting plugin', 'nyudo']

4. Add a proxy for your backend url in config/config.rb: AppConfig[:backend_proxy_url] = "http://example.com:8089"

Your archivesspace should now have 3 extra endpoints: /plugins/nyudo/repositories/:repo_id/archiveit/:resource_id, /plugins/nyudo/repositories/:repo_id/sumary/:resource_id, and /plugins/nyudo/repositories/:repo_id/detailed/:component_id

**Authentication**

The endpoints are configured to require an authenticated session from Archivesspace for a user account with read-repository permissions. This can be configured to a different permission setting, or no perissions at all, by modifying the nyudo.rb from the Controllers directory, and changing the argument to the permissions methods: ".permissions([:view_repository])"

**Archive-It.org Integration**

The plugin contains an endpoint to support integration with Archive-It.org. More information can be found here: https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/Archive-It-Integration

**Endpoint Summary**


The ArchivesSpace DO plugin adds three GET endpoints to the standard ArchivesSpace API:

[GET /plugins/nyudo/repositories/:repo_id/archiveit/:resource_id](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/archiveit-endpoint)

[GET /plugins/nyudo/repositories/:repo_id/sumary/:resource_id](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/summary-endpoint)

[GET /plugins/nyudo/repositories/:repo_id/detailed/:component_id](https://github.com/NYULibraries/Archivesspace-DO-Plugin/wiki/detailed-endpoint)

**Demo Application**

It is strongly advised to not have external applications make calls directly to the ArchivesSpace API. A demo application that consumes and display information with data from the API is available at: [https://github.com/NYULibraries/Composers-API-Demo](https://github.com/NYULibraries/Composers-API-Demo)