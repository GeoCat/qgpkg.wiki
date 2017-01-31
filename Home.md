# Workflow for Reading a Project from a gpkg
1. Create new project: done
2. Load Layer(s): done
3. Load and apply Style(s): done
4. ~~Enable OWS Server Service Capability~~
5. Fill metadata from OWC Context table: done
6. Zoom to bbox: done

QGIS metadata is created, based on a mapping between the properties on OWC context and the project and layer properties, depicted bellow. As this mapping is not 1:1, there is no round trip: i.e., **exporting back to gpkg would not include all the OWC attributes present in the original gpkg**.

## Mapping Between OWC Context Properties and QGIS Properties
### Project Properties
| OWC Property      | QGIS element  |
| ------------- |:-------------:| 
| Title      | Project Properties-> General-> General Settings-> Project Title; ~~Project Properties-> OWS Server-> Service Capabilities->  Title~~  | 
| Author.Name      | ~~Project Properties-> OWS Server-> Service Capabilities-> Person~~      | 
| Author.Email | ~~Project Properties-> OWS Server-> Service Capabilities-> Email~~      | 
| Rights      | ~~Project Properties-> OWS Server-> Service Capabilities-> Access Constraints~~      | 
| Where | ~~Project Properties-> OWS Server-> Service Capabilities-> WMS capabilities -> Advertised Extent~~      | 

_Note: For the time being we are not filling any properties related to the OWS server, which only make sense if the server is enabled. In the future we may detect if the server is enabled, **and in that case**, fill the capabilities metadata from OWC._

### Layer Properties
| OWC Property      | QGIS element  |
| ------------- |:-------------:| 
| Title      | Layer Properties-> Metadata-> Description->  Title; Layer Properties-> Metadata-> Description->  Short name  | 
| Abstract      | Layer Properties-> Metadata-> Description->  Abstract      | 
| Author.Name | Layer Properties-> Metadata-> Attribution -> Title      | 
| Scale.Min      | Layer Properties-> General -> Scale Dependent Visibility-> Minimum      | 
| Scale.Max      | Layer Properties-> General -> Scale Dependent Visibility-> Maximum      | 
| category.term | Layer Properties-> Metadata-> Description -> Keyword List       | 

![Screenshot of Project Properties](https://raw.githubusercontent.com/GeoCat/qgpkg/ows-spec/screenshot_project_properties.png)

![Screenshot of General Layer Properties](https://raw.githubusercontent.com/GeoCat/qgpkg/ows-spec/screenshot_layer_properties.png)

![Screenshot of Metadata Layer Properties](https://raw.githubusercontent.com/GeoCat/qgpkg/ows-spec/screenshot_layer_properties2.png)