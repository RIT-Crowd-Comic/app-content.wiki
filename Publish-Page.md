# Publish Page
## Layout
![image](https://github.com/RIT-Crowd-Comic/app-content/assets/89788775/b2ad6b39-f1c2-4054-8aa7-3ecba58c4504)
## Page Overview
The purpose of the publish page is for user to get one more overview of the panels that they are uploading and then place three branch hooks within the panels for future collaborators to build off of. The page has most of its functionality within BranchPlacer.tsx including event handlers and html.

## HMTL Elements
- Bootstrap Carousel
   > includes:
   > 3 img elements with onClick event responses
   > Carousel control buttons to shuffle between img elements
- Add Branch Hook button
- Remove Branch Hook button
- Max Branch label
- Label that tracks total amount of branch hooks
- Publish button

## Funcitonality
### On load
On load the img elements in the carousel will be populated with the uploaded images from the create page. 
### Adding a Branch
The user can click on the Add branch hook button which will set 'adding' to true. When 'adding' is true, the user can click on a panel and add a branch hook to that panel (As of right now, there is not functionality for when on the panel the user clicked), but will store an x & y value along with which panel was clicked for branch hook positioning. 'adding' will then be set to false and 'branCount' will be increased by one. The branch hook tracker label will also display the new value for 'branCount'.
### Removing a Branch
Clicking on the Remove Branch button will undo the most recent branch addition and subtract 'branCount' by one.
### Publishing
Once the user has selected three branch hooks, they can then click the publish button and push all of the branch hook and panel set data to local storage. In the format shown in the [upload layout](https://github.com/RIT-Crowd-Comic/app-content/wiki/Current-Upload-Layout-to-Local-Storage-(6-14)) page.
