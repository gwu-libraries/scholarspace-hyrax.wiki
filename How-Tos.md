### How to restart the solr index

This can be done by restarting the solr container: `docker restart scholarspace-hyrax-solr-1`

### How to delete a tombstone

Deleting an item leaves a "tombstone" in the Fedora repository which essentially holds the ID so that it can't be reused in this repository.  There may be occasions where we want to delete a tombstone; for instance, when re-loading items with predetermined IDs during migration of items from a previous instance of GW ScholarSpace.  This can be accomplished by `curl`ing to the Fedora API:

```curl -X DELETE "http://<Fedora-server-URL>:8080/fcrepo/rest/prod/a1/a1/a1/a1/a1a1a1a1/fcr:tombstone" -u fedoraUser:fedoraPassword```

where you would substitute the item's ID for `a1/a1/a1/a1/a1a1a1a1`, and substitute the username and password.  If successful, there should be no error or other output at the command line.

### How to reindex and generate thumbnails for items that don't have them yet.

```nohup rake gwss:reindex_everything RAILS_ENV=production &```

### How to generate the sitemap

```nohup rake gwss:sitemap_queue_generate RAILS_ENV=production &```

### How to find the work parent of a given fileset (Rails console)

```ActiveFedora::SolrService.query("file_set_ids_ssim:(#{file_set_id})").first```

where `file_set_id` is the ID of a `FileSet` object.

### How to delete an item via the rails console

### How to... 