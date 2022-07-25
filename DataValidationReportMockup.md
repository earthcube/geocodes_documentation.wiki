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
[Review Your Sitemap using Sitemap Assay Notebook](https://github.com/gleanerio/notebooks/blob/master/notebooks/sitemap_assay.ipynb)

command: `glcon gleaner batch --cfgName {run:config}`

* JSON-LD Count: {summon:count}
  * JSON-LD per url from sitemap: {}  # may be more than one
* Error count during summon: {summon:errorcount}
* public summon bucket url: {}
  * you will need to use an s3 browser like (xx) to see the details rendered
* link to org prov record?
* (Which schemas are seen in a few records https://schema.org ... etc)

### Graph Summary
[Review the provenance information in the Org and Prov Notebook](https://github.com/gleanerio/notebooks/blob/master/notebooks/exploring/orgAndProv.ipynb)

command: `glcon nabu prefix --cfgName {run:config}; glcon nabu prune --cfgName {run:config}`

* JSON-LD Milled count: {}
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

### View in User Interface
* Links to a JSON-LD API Call for say 5 records
* Links to a dataset page for say 5 records
* link to an example search for the repository
* Link to a (Future) org page, or the org an prov notebook.

### Validate Triples by comparing to JSON-LD
* for CI, compare all data loaded, be sure triples are in there and what is expected.
* for Repository, 
### JSON
[JSON LD Validation ted haberman spira.. ](https://github.com/gleanerio/notebooks/blob/master/notebooks/validation/shacl_assay.ipynb)


# View Some Individual records
* provide links to the JSON-LD Schema and SHACL Validation


## Enhancement
* Do things link up with ECRR Tools