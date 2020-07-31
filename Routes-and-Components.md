## Components 
### Primary Components
* NavBar: Primary navigation tool; renders on every page.
* Channel: Displays message thread of specified channel to authorized users who have joined the channel. If the user has not joined the channel, it renders a page inviting them to join the channel. 
* User Profile: Displays profile details and form to edit them. 

### Secondary Components
* Create Channel Form 
* Edit Profile Form 
> Note: All secondary components will be rendered as 
***

## Routes 
* `/:workplaceId` - Redirects to default 'General' Channel component 
* `/:workplaceId/:channelId` - displays Channel component
* `/:workplaceId/:channelId/user_profile/:userId` - displays user profile details 