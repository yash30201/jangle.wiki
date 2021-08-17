# Developer thoughts and learnings

This page is devoted to accumulating all the things I learnt after grinding countless hours while debugging the application. Also, it contains some points where I felt this was a very useful technique

+ In react, the order in which CSS is applied to the components is bizarre. I thought that the first priority would have been given to the CSS file imported in that particular component.js file. The solution was to give each element where CSS is to be applied a className and then apply CSS through that className.

+ I once faced an error saying *in history.push('route name), push was called on null*. The solution was to use the useHistory hook from `react-router-dom`.

+ To test and get boolean results for a string to satisfy a regex : <br> regex string.test(out string)<br> For eg : `/(?=.*[0-9])/.test('342353')` will return true

+ To fire an event before refresh/tab closure,<br>
```javascript
useEffect(() => {
  window.addEventListener("beforeunload", functionToRun);
  return () => {
    window.removeEventListener("beforeunload", functionToRun);
  }
}, []);
```

+ To run async functions in useEffect, define an async function using useCallback hook and then run that inside the useEffect.

+ We can do things like `event.currentTarget.parentNode.children[i].classList.remove` and `event.currentTarget.classList.add('active')`.

+ To animate any widget first define a transition effect using<br>
```css
@keyframes nameOfThis{
  from{}
  to{}
}
```
  + Now for the animation to start as soon as the element is loaded, add `animation-name: nameOfThis` in the CSS of the element.
  + If you want to programmatically start the animation, make it so that when a className is programmatically added and then apply take animation to this class name.

+ Axios throws an error whenever the status code is not 200, be sure to catch the error and process accordingly.

+ In Axios, we only need to send an object as a body, it automatically converts into JSON.

+ For sockets, it is very important to do clean up after setting up listeners!. Also while doing so, make sure to use the same function as used while socket.on.
