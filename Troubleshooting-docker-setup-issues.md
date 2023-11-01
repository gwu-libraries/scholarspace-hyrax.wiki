|  |  | 
| ----- | ---- |
| Symptom  | Log contains an error that looks similar to: <br> `scholarspace-hyrax-pg-hyrax-1    \| ERROR:  relation "sipity_roles" does not exist at character 566`<br>`scholarspace-hyrax-pg-hyrax-1    \| STATEMENT:                SELECT a.attname, format_type(a.atttypid, a.atttypmod),`<br>`scholarspace-hyrax-pg-hyrax-1    \| 	                     pg_get_expr(d.adbin, d.adrelid), a.attnotnull, a.atttypid, a.atttypmod,`<br>`scholarspace-hyrax-pg-hyrax-1    \| 	                     c.collname, col_description(a.attrelid, a.attnum) AS comment` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	                FROM pg_attribute a` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	                LEFT JOIN pg_attrdef d ON a.attrelid = d.adrelid AND a.attnum = d.adnum` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	                LEFT JOIN pg_type t ON a.atttypid = t.oid` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	                LEFT JOIN pg_collation c ON a.attcollation = c.oid AND a.attcollation <> t.typcollation` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	               WHERE a.attrelid = '"sipity_roles"'::regclass` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	                 AND a.attnum > 0 AND NOT a.attisdropped` <br>`scholarspace-hyrax-pg-hyrax-1    \| 	               ORDER BY a.attnum` <br>|
| Probable root cause  | Database migrations have not yet been run. |
| Recommended solution  | Run database migrations (see README) |

## Questions to consider

* Is solr running?  If not, can it be successfully started with `sudo service solr start` on the Fedora/Solr server?

* TBD