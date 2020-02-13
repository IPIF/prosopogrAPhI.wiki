In 2019 Sebastian Stoff (Graz) developed a timeline visualisation based on the API definition: http://glossa.uni-graz.at/gamsdev/stoffse/erla/career_tool/ as a proof of concept. Be aware that the resource might not be available continuously.

### Usage of the prosopogrAPhI
Used endpoints:
- /ipif/persons/name?suche=MY_SEARCH_PARAM
  (for querying PersonsResponse type see OpenApi specification)
- /ipif/statements/personId?personId=PERSON_ID
  (for querying Person type according to the OpenAPI specification)

### Description
- 

### Current state of development
- Mocking server responses through mocked ajax calls returning static test data for Telemann.
- Adapted tool to new specification defined in the "refs" branch.
-  

### Technical Details:
React based client without implemented routing features.
(no React-Router or Redux) 

Major Dependencies:
- React 16 
- Typescript
- Leaflet