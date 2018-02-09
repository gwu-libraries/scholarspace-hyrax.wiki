|  |  | 
| ----- | ---- |
| Symptom  | ```rake aborted! Ldp::BadRequest: RDF was not parsable: [line: 8, col: 1 ] Broken token (newline): ;```  |
| Probable root cause  | Control characters such as tabs, etc. in metadata fields in the XML.  Ref https://github.com/gwu-libraries/scholarspace-hyrax/issues/96 |
| Recommended solution  | Unzip the zip file, edit the control characters out, update the zip with the new XML (use `zip -u`), then re-run `etd_loader.py` |


|  |  | 
| ----- | ---- |
| Symptom  | TBD  |
| Probable root cause  | TBD |
| Recommended solution  | TBD |
