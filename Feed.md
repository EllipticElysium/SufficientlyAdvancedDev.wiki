The feed will tie in heavily with the [Versioning system](https://github.com/EllipticElysium/SufficientlyAdvancedDev/wiki/Versioning-system)

The feed is likely what a user will see on the home page when they first load up the site, it will display a list of acticles to be recommended to the user.

### Public Users
Public users will have no way to set their preferences and they will all be shown the same content.
The exact order/priority for listing blogs is not confirmed. It will not be based solely on published date as it will consider recently updated blogs as well, placing different priority on major vs minor updates.

### Authed Users
Authed users will use the same basic feed logic as public users, however they will have the option to customise their feed with options including but not limited to:
 - subscibing to specific authors
 - following specific tags/topics
 - subscribing to a specifc blog and it's updates

these settings will be stored at the user level.

both public and authed users will have access to search, filter, and order options in their feed. Authed users will be able to save "custom feeds" so they can quickly enable the settings they use most frequently.