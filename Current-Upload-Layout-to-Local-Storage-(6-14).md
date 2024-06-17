### Current layout for data 6/14

This data is uploaded to local storage in this format to upload all of the data created in the publishing page.

`export interface PanelSet{`

    `current_panel_set_uuid: string,`

    `parent_branch_uuid:string,`

    `image_paths: string[],`

    `branches: Branch[]`

`}`

`export interface Branch{`

    `panel: number,`

    `x: number,`

    `y: number,`

    `child_branch_uuid: string`

`}`


### Variables
```current-panel-set``` holds a string that is the uuid pointing towards this direct panel set. This uuid is what is used as the 'key' which is stored into local storage. 

```parent-branch_uuid``` holds a string of the uuid pointing towards the previous panel set that this panel set is branching off of

```image_paths``` holds an array of strings that hold the file data of the chosen images for the panels

```branches``` contains an array of branch interfaces which hold the following values: panel, x, y, child_branch_uuid

### Branch
```panel``` correlates with the panel that the branch hook was added to

```x``` & ```y``` are the values of the branch hook button on the panel

```child_branch_uuid``` is a generated uuid that will be used for the child panel set to point towards it