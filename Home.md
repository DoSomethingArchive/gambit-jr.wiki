## API

The Gambit Jr API provides the content we send from the [Gambit chatbot](https://github.com/DoSomething/gambit/wiki/Gambit-Jr).

* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/campaignbots
* http://dev-gambit-jr.pantheonsite.io/wp-json/wp/v2/donorschoosebots


## Development

### Deployment

Deployment is done by pushing to `master` on Pantheon. This Github repo is used as a remote per 
https://pantheon.io/docs/guides/collaborative-development/

Installing [Kalabox](http://www.kalabox.io/) is an easy way to develop locally, it integrates with Pantheon -- simply sign in and select Gambit Jr. to install on your localhost.

### Plugins

* [WP REST API](http://v2.wp-api.org/) -- provides the `/wp-json/wp/v2/` endpoints
* [Pods](http://pods.io/) -- provides custom content types, used to define `campaignbot` and `donorschoosebot` endpoints
* [Gambit](https://github.com/DoSomething/gambit-jr/pull/1) - custom plugin used to modify default responses returned by WP REST API
