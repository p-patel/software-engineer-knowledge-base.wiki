https://app.pluralsight.com/library/courses/react-fundamentals-update/

# Introducing Fundamentals
- React focuses narrowly on rendering and event handling of client-side UI components

## What is React?
- Rendering (converting the state of the user interface into DOM objects that the browser can use to produce the user interface) and event handling only.  Similar to view engines like ASP.NET's Razor. Event handling allows the programmer to detect when the user interacts with their program and how the program should respond.
- Created and maintained by Facebook
- Novel ideas:
* Separates the calculation of UI changes from the application of those changes
* Popularised one-way data flow, enforces a symmetry between the UI model and rendered UI which leads to React's greatest strength - simplification of programming of UIs
* Virtual DOM - 
* Vanilla JS for templating
- Declarative over imperative style (UI is only changed by changing the state)
- Composable components - a simple interface: inputs (properties), outputs (callbacks). By implementing this interface, components can be freely nested allowing for easier and greater reuse. 