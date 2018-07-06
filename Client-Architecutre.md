Client is based on React, with redux to manage state, and React Router for routing.
Material UI v.0.20 is used as a UI library.
The following diagram describes the react components used 
![](https://github.com/UriZ/mcn-project-management/blob/master/clientComponents%20(1).png)


* Connected login contains login module, which uses FB sdk to login, and then dispatches login action ( to change state in store, which will render the login/feed screen)