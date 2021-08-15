# Walkthrough

This article speaks about the structure, inter-relation, code style and code practices used and learnt during the development.

---

Firsly, lets talk about the modules/packages used.

- React: for JSX, useState, useEffect, useContext, useCallback
- React-router-dom: for BrowserRouter, Switch, Route and useHistory
- Axios: for sending requests to server's rest api
- react-redux: wrapper for accessing redux, the state management tool
- socket.io-client: Library for connecting and working with server's socket.io's socket.

---

### Socket.io-client

Method to create a central socket.io client object and reuse it throughout the app:
```js
import socketio from 'socket.io-client';
import React from 'react';
const SOCKET_URL = 'https://jangle-api.herokuapp.com/';
export const socket = socketio.connect(SOCKET_URL);
export const socketContext = React.createContext();


// and in index.js file, wrap every thing in socketContect.Provider
ReactDOM.render(
  <Provider store={store}>
    <socketContext.Provider value={socket}>
      <App />
    </socketContext.Provider>
  </Provider>
  ,
  document.getElementById('root')
);
```

---

### App flow

+ Firstly, store and socket are connected centrally.
+ Then main App is injected into the root-div element, where content is choosen by router
+ In signup/ login screens : Simply a form is built and onSubmit logic is put.
  + On submission, auth details are logged into localStorage and then user is forwared to dashboard.
+ Dashboard is the base url, it checks whether user is autherised to not, and the sends to respective app or login screen.
  + If logged in, then user's details are fetched, resux store is updated with this details and socket.io is sends connection message to server's socket.
+ Navigation bar just hosts the logout button for now, on logout, it erases the ISLOGGEDIN key from localStoage.
+ In rest of the app, its divided into chatList and chatContent, both connected via callbacks
+ Chatlist fetches rooms of user, updates the store and then renders the chatList.
+ Chat list further hosts a new connection cum search user pop up for which it supplies its callback to select chat
+ Chat content uses room's detail to fetch messages(currently paging is functionality of server is not utilised in front end)
+ socket listeners are set up to listen and update newly received messages.
+ Chat is scrolled down every time chatMessages list changes.
+ Key event handler is set up to track and learn that enter key means send.
+ Axios functions are all written down in js files and imported according to use.