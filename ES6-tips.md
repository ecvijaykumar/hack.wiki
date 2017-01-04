
# Destructuring

Destructuring allows us to yank values from an array or object, which grants a readability bonus. Here's how it works:
let [a, b] = [1, 2];
// a === 1
// b === 2

let { ui, name } = this.props;
// ui === this.props.ui;
// name === this.props.name

let { blogpost: { title, slug } } = this.props;
// title === this.props.blogpost.title;
// slug === this.props.blogpost.slug;
# Function Binding (::)

Function binding (simply ::) is a time-saver and readability bonus for binding scope to a callback within your components.1

class Link extends Component {

  click() {
    console.log(this.props);
    console.log('Clicked with scope', this);
  }

  render() {
    return <a href='#' onClick={ ::this.click }>Click me!</a>
  }

}
Adding the function bind syntax to ::this.click converts down to this.click.bind(this), ensuring that your callbacks in a component are called with this scoped to the component.
The documentation and proposal can be read at https://github.com/zenparsing/es-function-bind.
Spread operator (...)

The spread operator allows us to expand an object or array without iteration:
import * as postActions from 'actions/posts';
import * as userActions from 'actions/users';

let actions = (dispatch) => {
  return bindActionCreators({ ...postActions, ...userActions}, dispatch);
}
In this example we create a new object containing all values from postActions and userActions in one line.

# Currying
`const sum = function(a) {`
  `return function(b) {`
    `return a + b`
  `}`
`}`

`sum(3)(4)`
  `// returns 7`