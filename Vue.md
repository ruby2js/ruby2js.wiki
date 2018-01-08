Vue is lightweight, simple to understand, and doesn't try to take over your app. As such it is a very good fit to start making an existing Rails app more dynamic. This filter assumes that you either know [Vue](https://vuejs.org/v2/guide/), or read up on it while reading this. We'll go through some of the examples that are mentioned in the vue docs.

## Classes and methods

One of the main features of the vue filter is that it lets you structure the vue app or component as a ruby class.
Instance methods of the class, become data members for Vue. The `initialize` method becomes the `data()` method in vue.

```ruby
    class App < Vue
      options el: '#app'
      def initialize
        @message = 'Hello Vue! Ruby2Js here.'
      end
    end
```

becomes:

```javascript
    var App = new Vue({
               el: "#app", 
             data: function() {
                 return {
                   message: "Hello Vue! Ruby2Js here."
                 }
             }})
```
      
## App and components

For the above example to work, we **had** to derive from Vue class, and the class name became the js variable name. This works well for apps. But what if you want to write a Vue component.

The filter detects if your class has a `render` method, **or** a template definition.

```ruby
    class FooBar<Vue
      def render
      end
    end
```
```javascript
    var FooBar = Vue.component("foo-bar", {
        render: function($h) {
          return $h("span", [])
        }
      })
```
```ruby
    class TodoItem <Vue
      template '<li>{{ todo.text }}</li>'
    end
```
```javascript
    var TodoItem = Vue.component("todo-item", {
       template: '<li>{{ todo.text }}</li>'
      ...
      })
```
notice also how the class name becomes the variable name, as before, but also the component name in kebab-case (as per Vue convention)
   