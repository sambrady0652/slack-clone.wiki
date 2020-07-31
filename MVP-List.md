## Slack-Clone Minimum Viable Product Features

### User Profile
* Users will sign up/sign in, and their session will be persisted until they log out. 
* Users will be able to upload a photo as well as relevant details* about themselves
* Once a user is signed in, they have access to their workplace's list of channels through the left-side navbar.
> *details include first name, last name, title, imageUrl, title, and a list of joined channels.

### Channels 
* Users can search for, join, and leave existing channels through features on the navbar.
* Joined channels will appear in the navbar. clicking on a channel will display that channel.
* Each channel will contain a members list, a topic, and a log of messages sent from other members of the channel. 
* Users have full CRUD capability with messages in the channel, and they can Like/Unlike messages. 
* Channels will be protected routes: If a user is not a member of the channel, they will be unable to view the channel. 
> note: seed data includes 'conversations' from other users to fill the channels.

### Direct Messaging 
* Users who are authorized on the same workplace will be able to send messages directly to one another, or in groups of people.
* Users will be notified when they receive a direct message.  

## Site and Database hosted by Heroku 
