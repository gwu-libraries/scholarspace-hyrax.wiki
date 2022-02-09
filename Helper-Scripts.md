# Migrating values from one metadata field to another
## Migrating DOI's from the `related_url` to `doi` field
```ruby
## Need to do this because the related_url_tesim is indexed as a TextField and as such does not support string wildcard queries
data = ActiveFedora::SolrService.query("related_url_tesim:['' TO *]", rows: 10000)
### Filter all records with non-null values in related_url_tesim to find those with at least one DOI
with_dois = data.select do |record|
        record["related_url_tesim"].any? { |url| url.starts_with? 'https://doi' }
end
# Get work ID'sRAIL
ids = with_dois.map {|d| d.id}
ids.each do |id|
        # Get ActiveRecord object for that work
	work = GwWork.find(id)
        # Exchange URL and DOI fields
	doi = work.related_url
	work.doi = doi
	work.related_url = []
	work.save
end
```