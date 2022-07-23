This is the base story for data loading and validation

# **Configuration**
* create a set of data loading configurations with glcon config
  * ci - push to bucket (gleaner) 
    * just the [ test dataset sheet](https://docs.google.com/spreadsheets/d/1G7Wylo9dLlq3tmXe8E8lZDFNKFDuoIEeEZd3epS0ggQ/edit#gid=29069059)
  * ci2 - push to bucket (ci2). 
     * two or more repos, add a new sheet
     * Run twice
     * (additional validation)check for duplication

# Data loading functionality

## **Spec**: Summon working

> run the data load `./glcon gleaner batch --cfgName {ci|ci2}`
* count of records from a sitemap (matches) count of records that made it into the bucket
* Does the s3 bucket have the metadata for the file (source url).
* possible tool: [sitemap assay](https://github.com/gleanerio/notebooks/blob/master/notebooks/sitemap_assay.ipynb)

**Spec**: JSON-LD data load to triple store
> `./glcon nabu prefix --cfgName {ci|ci2}`
* count of files in s3 bucket (matches) count of graphs for an organization/record
* For (all):
  * retrieve JSONLD
    * urn
  * retrieve a graph by a urn from the service api
    * did we get a record
    * does information (name, urn, [other properties]) match 
( **future** % of data load  if > N records; decide on level  of performance)

## spec: org provenance information
> this is done by nabu
* where is the org provenance, does it look useful.
* possible tool: https://github.com/gleanerio/notebooks/blob/master/notebooks/exploring/orgAndProv.ipynb



# UI Functionalty
## **Spec**: JSON LD Renders in UI
* for a random number of jsonld in org.
  * create a set of curl url
  * open in a web test suite (selenium, etc) and see that they at least partially render to expectations

## **Spec** Tool Linkage:
* for a set of known files, do we match the look linkages. 
  * This probably  needs to be an approval test. 

# Repository JSON LD Validation

## **Spec**: expected JSON-LD

possible tooling: https://github.com/gleanerio/notebooks/tree/master/notebooks/validation
* validate jsonld using ?
* does it have xxxx

