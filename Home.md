# Welcome

## Quest v1 APIs
* v1/auth/
    * [Authorize and get an access token](v1/Authorization)
* v1/apps/:app_uuid/beacons
    * [List application beacons](v1/List application beacons)
* v1/apps/:app_uuid/stores
    * [List application stores](v1/List application stores)
* v1/beacons/:uuid/:major/:minor/stores
    * [List beacon belonging store](v1/List beacon belonging store)
* v1/beacons/:uuid/:major/:minor/flyers
    * [List beacon flyers](v1/List beacon flyers)
* v1/beacons/:uuid/:major/:minor/notifications
    * [List beacon notifications](v1/List beacon notifications)
* v1/stores/:store_uuid/beacons
    * [List store beacons](v1/List store beacons)

### Errors
* [Errors](v1/Errors)

* * *
## Wiki features

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://shinechen@bitbucket.org/shinechen/quest-node.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.
