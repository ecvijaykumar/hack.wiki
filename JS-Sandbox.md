# Java Script Learning

Nice article on usage of array filters, map, reducers and using composition.
[Composition](http://blog.ricardofilipe.com/post/javascript-composition-for-dummies)

# Containers Vs Components

I would refer to this article on when to use containers vs components.
[React Containers and Components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.iwaecmbp7)

# Object Spread Usage

The simplest way to avoid this problem is to avoid mutating values that you are using as props or state. For example, the handleClick method above could be rewritten using concat as:
    handleClick() {
      this.setState(prevState => ({
      words: prevState.words.concat(['marklar'])
     }));
   }

ES6 supports a spread syntax for arrays which can make this easier. If you're using Create React App, this syntax is available by default.

    handleClick() {
       this.setState(prevState => ({
         words: [...prevState.words, 'marklar'],
       }));
   };
You can also rewrite code that mutates objects to avoid mutation, in a similar way. For example, let's say we have an object named colormap and we want to write a function that changes colormap.right to be 'blue'. We could write:

    function updateColorMap(colormap) {
       colormap.right = 'blue';
    }
To write this without mutating the original object, we can use Object.assign method:

   function updateColorMap(colormap) {
      return Object.assign({}, colormap, {right: 'blue'});
   }
updateColorMap now returns a new object, rather than mutating the old one. Object.assign is in ES6 and requires a polyfill.

There is a JavaScript proposal to add object spread properties to make it easier to update objects without mutation as well:

    function updateColorMap(colormap) {
        return {...colormap, right: 'blue'};
    }
If you're using Create React App, both Object.assign and the object spread syntax are available by default.

