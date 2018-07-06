Client is based on React, with redux to manage state, and React Router for routing.
Material UI v.0.20 is used as a UI library.
The following diagram describes the react components used 
![](https://github.com/UriZ/mcn-project-management/blob/master/clientComponents%20(1).png)


* Connected login contains login module, which uses FB sdk to login, and then dispatches login action ( to change state in store, which will render the login/feed screen)
* Connected feed loads the data (get match) in component did mount . the feed data is dispatched to store - and rendered in render (in render we us the feed data we got form the store - we pass it to feed in props)
* the top component is a connected filter - bottom is the feed. The connected filter gets the user pref from the store, and renders the filter drwaers. each update disaptches the pref to the backend and the store, and the fitlers are rerendered