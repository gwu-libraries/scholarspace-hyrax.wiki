### Notes
- Configuration is located in `config/initializers/oai_config.rb`. 
- Options derive from [Blacklight's OAI provider Gem](https://github.com/projectblacklight/blacklight_oai_provider)
- Blacklight Dublin Core schema has been modified (`oai_dc_etd`) to support XML attributes for the following fields (relevant to ETD's):
  - Advisor (attribute of `dc:contributor`)
  - Committee Member (attribute of `dc:contributor`)
  - Degree (attribute of `dc:description`)
  - GW Affiliation (attribute of `dc:description`)

#### Triggering the harvest in Primo
- The Alma import job will run monthly, harvesting any records in the `GwEtd` set added since the last harvest.
- To trigger the job manually, your Alma account must have Discovery Admin privileges. 
  - Log into Alma, and from the **Discovery** menu, select **Discovery Import Profiles**. 
  - From the menu to the right of the `GWSS-ETD` profile, select the **Run** option.
  - To monitor the job, select **Admin->Monitor Jobs** from the main Alma menu. You should also receive an email report when the job has finished.