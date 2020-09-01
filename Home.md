Welcome to the TodoEmberJS wiki!

**@tracked [variable name] = [type]** => _This line creates a dynamic value called count, which you can stick inside of the template instead of hard coding it._

**@action [function(params)]**=> _An action is a JavaScript method that can be used from a template._

(1) I am having trouble re-redering the model after a delete. Probable cause: https://github.com/emberjs/ember.js/issues/11880 => currently investigating to understand it.

--- UPDATE --- 
(1) found a dirty workaround: I stopped using the `model` from `app/routes/todo.js` and used a variable inside the `app/components/todo-app.js` and it works, it re-render the view. Now I have to isolate the side effect/behaviour between the two different approaches. 


Notable article found: 

1. [Designing immutable data flows in ember](https://pusher.com/sessions/meetup/emberfest/designing-immutable-data-flows-in-ember)
2. [Ember.js: The Perfect Framework for Web Applications](https://www.sitepoint.com/ember-js-perfect-framework-web-applications/)
3. [What are Controllers used for in Ember.js?](https://medium.com/ember-ish/what-are-controllers-used-for-in-ember-js-cba712bf3b3e)
4. [Application Design in Ember.js](https://www.codementor.io/@bryancrotaz/reusable-maintainable-design-emberjs-architecture-du108148k)
5. [Ember-JS Doc](https://guides.emberjs.com/release/)
6. [The Ember.js testing guide, I made for myself](https://medium.com/@sarbbottam/the-ember-js-testing-guide-i-made-for-myself-c9a073a0c718)