> **For this to work, PullRequest [#41](https://github.com/openplans/treekit/pull/41) needs to be integrated into master and app.treekit.org shall be configured as a CNAME entry, not as a redirection to openplans.github.io/treekit**

This describes the steps to be taken in order to add a new city to the app. 

### Step 1: insert configuration in CartoDB table

A new row should be added to the table `survey_areas` with the information for the new city.

1. Add a point - will be used to center the map
2. Insert attributes

  * `urlparam` - browser URL, will be used to get the rest of configuration. ie: `app.treekit.org?loc=cty`
  * `area_prefix` - if not void, will be appended to the `species_list_live`. For example, if `area_prefix=hk` the app will load `hk_species_list_live` table instead of `species_list_live`
  * `zoom` - will be used to set the bounding box of the map

![Creating new areas](https://cloud.githubusercontent.com/assets/583546/2654560/466f134e-bfd5-11e3-83fd-2e3658753d5a.gif)

### Step 2: config a new URL for users (optional, but handy)

In order to start mapping, tell people to visit `urlparam` URL (ie: `app.treekit.org?loc=cty`) with their phones.

In some cases, having a short city URL would be handy when users are in field gathering data. For the sake of commodity, a subdomain can be created:

1. Create a new subdomain for the new city as a redirection to the `urlparam` attribute in `survey_areas` table. ie: `newcity.treekit.org` redirection to `app.treekit.org?loc=cty`

### Step 3: enjoy gathering data!

Enjoy the field session!