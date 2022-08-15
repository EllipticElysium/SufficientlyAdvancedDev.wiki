There will be three basic states in the initial deployment
 - Public
 - Basic user
 - Admin user

All blog content and viewing etc... will be available publicly and requires no auth
commenting, signing up for notifications, saving some user settings will require user to be logged in and verified
creating/editing blog posts requires admin permissions.

There will be lots of methods for sign up / log in, basic email/password + lots of third party integrations
 - google
 - microsoft
 - amazon
 - github
 - others?

Facebook will not be an authentication option.

All authentication will be handled by [NextAuth](https://next-auth.js.org/getting-started/introduction) using ssr


We will offer a "remember me" functionality that will store a cookie on the user's browser, this is exempt from cookie notice rerquirements so we will not need a cookie banner.