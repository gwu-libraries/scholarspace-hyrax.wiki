| | |
| ----- | ---- |
| Symptom  | Thumbnails aren't available on landing pages for some items (especially recently uploaded items) |
| Probable root cause  | Reindexing hasn't been run since those items were ingested |
| Recommended solution  | Run reindexing |


| | |
| ----- | ---- |
| Symptom  | Attaching PDFs to items results in an error  |
| Probable root cause  | One possible root cause is that the ImageMagick policy.xml file has been overwritten by an update, and no longer allows PDF characterization |
| Recommended solution  | Modify policy.xml |

## Questions to consider

- Is solr running? If not, can it be successfully started with sudo service solr start on the Fedora/Solr server?

- TBD