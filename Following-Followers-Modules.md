## General Information

The following/followers screens have been added to the **Profile** component.

The routes for these screens are:
`profile/follow/following`
`profile/follow/followers`

***

## Events and Helpers

In the `app/client/templates/profile/follow.js` file, the reactive button is defined in the `'click .js-follow'` event

If a user is being followed, 'data-following' should be set to `true`, otherwise, it should be set to `false`.