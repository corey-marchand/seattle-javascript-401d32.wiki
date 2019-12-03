# Read 37

## Creating a Form — Controlled Component vs. Uncontrolled Component 

* React offers a stateful, reactive approach to building forms. 
  Unlike other DOM elements, HTML form elements work differently 
  in React. The form data, for instance, is usually handled by 
  the component rather than the DOM, and is usually implemented 
  using controlled components. 

* Ex: 

```
 class NameForm extends Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(e) {
    alert('The value is: ' + this.input.value);
    e.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```