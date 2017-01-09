# Workflow for Reading a Project from a gpkg
* Load Layer(s)
* Load Style(s)
* Zoom to bbox
* Fill metadata from OWC Context table

# Mapping Between OWC Context Properties and QGIS Properties
## Project Properties
| OWC Property      | QGIS element  |
| ------------- |:-------------:| 
| Title      | Project Properties-> General-> General Settings-> Project Title; Project Properties-> OWS Server-> Service Capabilities->  Title  | 
| Author.Name      | Project Properties-> OWS Server-> Service Capabilities-> Person      | 
| Author.Email | Project Properties-> OWS Server-> Service Capabilities-> Email      | 
| Rights      | Project Properties-> OWS Server-> Service Capabilities-> Access Constraints      | 
| Where | Project Properties-> OWS Server-> Service Capabilities-> WMS capabilities -> Advertised Extent      | 

## Layer Properties
| OWC Property      | QGIS element  |
| ------------- |:-------------:| 
| Title      | Layer Properties-> General-> Layer Name; Layer Properties-> Metadata-> Description->  Title  | 
| Abstract      | Layer Properties-> Metadata-> Description->  Abstract      | 
| Author.Name | Layer Properties-> Metadata-> Attribution -> Title      | 
| Scale.Min      | Layer Properties-> General -> Scale Dependent Visibility-> Minimum      | 
| category.term | Layer Properties-> Metadata-> Description -> Keyword List       | 
