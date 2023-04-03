### Notes
- Configuration is located in `config/initializers/oai_config.rb`. 
- Options derive from [Blacklight's OAI provider Gem](https://github.com/projectblacklight/blacklight_oai_provider)
- Blacklight Dublin Core schema has been modified (`oai_dc_etd`) to support XML attributes for the following fields (relevant to ETD's):
  - Advisor (attribute of `dc:contributor`)
  - Committee Member (attribute of `dc:contributor`)
  - Degree (attribute of `dc:description`)
  - GW Affiliation (attribute of `dc:description`)