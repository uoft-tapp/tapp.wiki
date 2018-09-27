This page will contain details about the backend schema.

When we are looking at creating the new schema, we should probably merge the Offers and Assignments tables.  Right now they are not related by foreign keys so it is possible to get some inconsistencies.  

The DDAH tables need a very serious look.  For example, we may want to keep the Task table from the development branch.