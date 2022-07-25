# Data Loading Report

* Repository Name: {repo:name}
* Repository Shortname: {repo:short}
***
## Run:
* Start: {run:starttime}
* Runtime: {run:runtime}
* config source: {run:config}
* bucket base: {run:config:base} 


***
## Basic Information

*** 
### Sitemap Summary
* Repository SiteMap URL: {repo:Sitemap}
* Repository SiteMapType: {repo:SitemapType}
* Sitemap Count: {sitemap: count}
 
### Summon
command: `glcon gleaner batch --cfgName {run:config}`
* JSON-LD Count: {summon:count}
  * JSON-LD per url from sitemap: {}  # may be more than one
* Error count during summon: {summon:errorcount}
* public summon bucket url: {}
  * you will need to use an s3 browser like (xx) to see the details rendered

### Graph Summary
command: `glcon nabu prefix --cfgName {run:config}; glcon nabu prune --cfgName {run:config}`
* JSON-LD read count: {}
* Triples Milled Count: {}
* public milled bucket url: {}
  * you will need to use an s3 browser like (xx) to see the details rendered
* Unique Graph Count: {nab:count}
* Error Count during Graph Generation: {}


## Validation
### Data Loading
retrieved and milled summary:


|     | Sitemap         | JSON-LD Count | Milled Count from s3 | Graph Count from Triplestore |
| ---- | -------------   | --------------| -------------------- | ---------------------------- |
| count | {sitemap:count} | {summon:count} | {nabu: milled} | {graph: count} |
| errors | {sitemap:errors} | {summon:errors} | {nabu: errors}  | {graph: errors} |
| loss |  |  |  |  |
  * messages about issues:
    * sitemap count == jsonld
    * more jsonld that sitemap
    * high losss during graph generation

### JSON
Some Summary of JSONLD 


## Enhancement
* Do things link up with ECRR Tools