# OASIS mandatory fields
***

| Field ID | Field Name               | Notes
|----------|--------------------------|----------------------------------------|
| 1        | oasis_id                 | Unique identifier for the OASIS record |
| 2        | event_type               | URIs from [FISH Event Types](http://purl.org/heritagedata/schemes/agl_et). There may be multiple event types per record |
| 3        | reason for investigation | URIs from [OASIS Reason for Investigation](http://purl.org/heritagedata/schemes/ee833bdc-4cf1-4fbf-9282-29e75655855d) |
| 4        | Country	              | URIs from [OS Open Names](http://data.ordnancesurvey.co.uk/datasets/boundary-line) |
| 5        | Site name                | Free text |
| 9a       | Grid reference (geom_ngr)| Generated through form (mapping application). This will store either a point, line or polygon in a single geometry field (using PostGIS), using the OSGB36 crs. There can be multiple rows per record. |
| 9b       | Grid reference (geom_ll) | Generated through form (mapping application). This will store either a point, line or polygon in a single geometry field (using PostGIS), using the WGS84 crs. There can be multiple rows per record. |
| 15       | County                   | URIs from [OS Open Names](http://data.ordnancesurvey.co.uk/datasets/boundary-line) |
| 16       | District                 | URIs from [OS Open Names](http://data.ordnancesurvey.co.uk/datasets/boundary-line) |
| 17       | Parish                   | URIs from [OS Open Names](http://data.ordnancesurvey.co.uk/datasets/boundary-line) |
| 18       | HER                      | Auto generated |
| 19       | National body            | Auto generated |
| 22       | Project title            | Generated in form |
| 23a      | Start date               | Generated in form |
| 23b      | End date                 | Generated in form |
| 24a      | Methodology              | Techniques used, from [FISH Event Types](http://purl.org/heritagedata/schemes/agl_et). There can be multiple values per record. |
| 24b      | Description              | Free text |
| 28       | Planning application ID  | Free text, and only if prompt (id3) = commercial |
| 31       | Project codes            | Type of code - OASIS Associated ID |
| 35       | Publication type         | URIs from [OASIS Paper and Digital Archive Component](http://purl.org/heritagedata/schemes/c31949b0-b6cf-4223-a2c0-c9a2048633ff) vocabulary |
| 91       | Type of report           | URIs from [OASIS Paper and Digital Archive Component](http://purl.org/heritagedata/schemes/c31949b0-b6cf-4223-a2c0-c9a2048633ff) vocabulary |
| 36       | Title of report          | Auto generated through form |
| 39       | Author / editor          | Author / Editor of report. Potential at a future date to assign ISSN to authors via the ADS Library, but the methodology for sustaining this is still not firmly established. |
| 44       | Date                     | year the report was published/issued |
| 45       | Publisher                | Organization publishing the report |
| 46       | Place of issue           | Place of publication. Could use OS, but of limited use for this data |
| 58       | Name of organization     | Auto generated |
| 50       | URL                      | URL of the report |
| 50a      | DOI                      | DOI of the report |
| 62       | Monument type            | URIs from monument type vocabulary corresponding to site location: [England](http://purl.org/heritagedata/schemes/eh_tmt2) / [Scotland](http://purl.org/heritagedata/schemes/1) / [Wales](http://purl.org/heritagedata/schemes/10) |
| 63       | Monument period          | URIs from period vocabulary corresponding to site location: [England](http://purl.org/heritagedata/schemes/eh_period) / [Scotland](http://purl.org/heritagedata/schemes/scapa) / [Wales](http://purl.org/heritagedata/schemes/11) |
| 64       | Artefact type            | URIs from object types vocabulary according to site location: [England & Wales](http://purl.org/heritagedata/schemes/mda_obj) / [Scotland](http://purl.org/heritagedata/schemes/2 ) |
| 65       | Artefact period          | URIs from period vocabulary corresponding to site location: [England](http://purl.org/heritagedata/schemes/eh_period) / [Scotland](http://purl.org/heritagedata/schemes/scapa) / [Wales](http://purl.org/heritagedata/schemes/11) |
| 70       | Research outcomes        | Use selection from Research Frameworks list (non-LOD at time of writing) |
| OASIS+   | Solid geology            | If Geophysical module completed. Will use data from http://data.bgs.ac.uk/downloads.html |
| OASIS+   | Drift geology            | If Geophysical module completed. Will use data from http://data.bgs.ac.uk/downloads.html |

***
[\[back to index\]](./ld4he-index.md)
