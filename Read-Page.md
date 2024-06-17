# Current Read Page Display
![Screenshot_17-6-2024_11817_localhost](https://github.com/RIT-Crowd-Comic/app-content/assets/89934190/f6a01180-e42c-49f3-a87f-b97536802299)
To edit, find the displayed file in src/app/comic/page.tsx.

## How It Works (Currently)
Base trunk test panels are imported as static images. These are then passed into `Read()` (aka the displayed page) and set as the src of all 3 Image components respectively. Branch hook buttons are placed manually through css (temporary). The third branch hook button leads to the create page, mimicking what should happen when a user tries to see an empty/open branch.

### Elements (some are in-progress)
* Branch hook buttons (`#first-branch-hook`, `#second-branch-hook`, `#third-branch-hook`): If the corresponding branch is closed, the button will refresh the page to show the next set of panels (as well as the new branch hook button placements). Otherwise, the button will send the user to the create page. 
* Panels (`#first-panel`, `#second-panel`, `#third-panel`): Contains the Image components displaying the panel itself as well as any branch hook buttons in the panel
* Back button (`#back-button`): Refreshes the page to show the previous set of panels and buttons