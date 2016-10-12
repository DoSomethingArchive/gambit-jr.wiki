## API

* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots
* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots


## Development

### Deployment

Deployment is done by pushing to `master` on Pantheon. This Github repo is used as a remote per 
https://pantheon.io/docs/guides/collaborative-development/

### Plugins

* WP REST API -- provides the `/wp-json/wp/v2/` endpoints
* Pods -- provides custom content types, used to define `campaignbot` and `donorschoosebot` endpoints
* Gambit - custom plugin used to modify default responses returned by WP REST API
