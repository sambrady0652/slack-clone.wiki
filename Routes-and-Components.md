## Components 
### Primary Components
* NavBar: Primary navigation tool; renders on every page.
* Channel: Displays message thread of specified channel to authorized users who have joined the channel. If the user has not joined the channel, it renders a page inviting them to join the channel. 
* User Profile: Displays profile details and form to edit them. 

### Secondary Components
* Create Channel Form: Renders form with Name and Description inputs; creates and redirects to newly created channel. 
* Create Direct Message Form: Renders form with populated list of other Users in workplace. Click to select members to add to new Direct Message channel. 
* Edit Profile Form: Renders form with User's details. 
> Note: All secondary components will be rendered as 
***

## Routes 
* `/:workplaceId` - Redirects to default 'General' Channel component 
* `/:workplaceId/:channelId` - displays Channel component
* `/:workplaceId/:channelId/user_profile/:userId` - displays user profile details 