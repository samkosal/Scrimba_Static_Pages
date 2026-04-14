1. Where does React put all of the elements I create in JSX when I 
   call `root.render()`?
- assuming root is calling from the div id="root". then root.render() puts it all inside the div in the html.




2. What would show up in my console if I were to run this line of code:
```
console.log(<h1>Hello world!</h1>)
```
- An object!


3. What's wrong with this code:
```
root.render(
    <h1>Hi there</h1>
    <p>This is my website!</p>
)
```
- cannot have two sibling element trying to render, you need to have one. one way to fix this is encapsulating it with a <div>


4. What does it mean for something to be "declarative" instead of "imperative"?

- *Imperative* means we need to give specific step-by-step instructions on how to
accomplish a task.
*Declarative* means we can write our code to simply "describe" *what* should show up
on the page and allow the rool (React, e.g.) to handle the details on *how* to 
put those things on the page.

5. What does it mean for something to be "composable"?

We have small pieces that we can put together to make something
larger or greater than the individual pieces themselves.