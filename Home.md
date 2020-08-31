Welcome to the TodoEmberJS wiki!

**@tracked [variable name] = [type]** => _This line creates a dynamic value called count, which you can stick inside of the template instead of hard coding it._

**@action [function(params)]**=> _An action is a JavaScript method that can be used from a template._

(1) I am having trouble re-redering the model after a delete. Probable cause: https://github.com/emberjs/ember.js/issues/11880 => currently investigating to understand it.

--- UPDATE --- 
(1) found a dirty workaround: I stopped using the `model` from `app/routes/todo.js` and used a variable inside the `app/components/todo-app.js` and it works, it re-render the view. Now I have to isolate the side effect/behaviour between the two different approaches. 