# Background

The UN/UNESCO program [Ocean InfoHub](https://oceaninfohub.org/)(OIH) is developing a network called [ODIS](https://github.com/iodepo/odis-arch) (Ocean Data Information System) where national ocean data centres from around the world can expose their data catalogues, as a node inside ODIS, and allow their data catalogue to be discoverable.  POGO and OIH have begun talks to bring the OceanScape catalogue into the ODIS network.

# Key parts of the ODIS process

- leverages the schema.org profile (so that Google Dataset Search can also then find the catalogues, as well as ODIS)
- partners expose their data catalogue through their sitemap (that contains links to JSON-LD files, which are essentially a metadata record for each dataset in the catalogue) and then the sitemap is submitted through the Google Search Console) 
  - example JSON-LD files (and sitemap.xml) for another partner: [here](https://github.com/iodepo/odis-arch/tree/schema-dev-jm/book/tooling/notebooks/Exploration/data-ina-nodc)
- the ODIS-architecture then parses the visible sitemap from each partner and brings it into the OIH graph 

# Initial meeting minutes

You might find the initial discussion minutes helpful (discussion between Sophie (POGO), Jeff (OIH)):

- [[OceanscapePOGO-OIH-Meeting-2022-03-24]]

# Some Initial Technical Questions

Here are some opening technical questions, that would help OIH understand the OceanScape architecture:

- how are the projects and vessels data stored in OceanScape?

- are you leveraging a catalogue software?  (GeoNode, GeoNetwork, CKAN, etc)

- WordPress does have JSON-LD plugins, would you be available to help expose the OceanScape data through JSON-LD and your sitemap?

- we do have workarounds, for those partners that are unable to generate JSON-LD files (we can harvest their API and generate the JSON-LD)  In this case though we need to know what is behind the WordPress site