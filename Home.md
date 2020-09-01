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
7. [Fun State Management With Ember and Microstates](https://medium.com/@brandynlbennett/fun-state-management-with-ember-and-microstates-e6027a9dedb9)
8. [React Vs Ember Part 2 State Management](https://developertown.com/react-vs-ember-part-2-state-management?__cf_chl_captcha_tk__=dd18cdcbd39f6eeed45a37d88b01ad9d5168782c-1598960596-0-AZQONOJWmKWbzfKjx9v8TwEyoeUGwLeN8fwBskK55UI3JnbI6S-F0fr4g0mWwpHsqijkAjcUKQAGDxLTkenr1U83zkl75VS-XrtXgn9atnrLN0MlESsx0A98iKC7dn5gny67JxkK6Qvf_XsbJ0BA665meovr7_-kAkAF0W_1IDuJHWA-vAFEL0mYrBYF8lx-pbhHN0XUW0B2JvKlCIpI2UB0CHZsqH4XblqVf8ejpdPzvaTpwyFQNUxWRodOPyOfZvWo-3OS-vlFV0GaOTyK5RLwm5KgX8yrHrOUzntXFB4OKzJCgu2fiQqtiaAGtLddF5qoYjchWnKYqYS8j6c4mA0OpWRhgcEiFUzV6_mddCf9jFkPlAw_I7LkMwYsGy7coVrmM_0opAhO-91EpCmNVeuyzbHUOaT6kZ6Ko-yA9Zf9fcUA0-mByVr0QvVNzZEiUjusB8pwuuRrmMWY9D43Em1dUaJdE_XXcVyNsQAgimoqxvqFOwXmnlqB7S_5l3yLgWsGd0gL3TqdTbcHe-5PcvK1XE8NJN24X7SMcfmy7zRe4eT3PqQbtDu10SMyQUxNiQ7J1ikg_KmDDcyF2n9dpBbtqNsARLoNLEaUCmNrrHeX)