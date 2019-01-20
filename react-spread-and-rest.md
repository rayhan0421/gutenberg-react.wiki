
Rest Properties

***

Rest properties collect the remaining own enumerable property keys that are not already picked off by the destructuring pattern. Those keys and their values are copied onto a new object.
    Spread Properties

      ` let { x, y, ...z } = { x: 1, y: 2, a: 3, b: 4 };
      x; // 1
      y; // 2
      z; // { a: 3, b: 4 }`

***

Spread properties in object initializers copies own enumerable properties from a provided object onto the newly created object.
       ` let n = { x, y, ...z };
       n; // { x: 1, y: 2, a: 3, b: 4 }`


      `var props = { foo: 'default' };
      var component = <Component {...props} foo={'override'} />;
      console.log(component.props.foo); // 'override'`

spread Attributes
Now you can use a new feature of JSX called spread attributes:


        ` var props = {};
        props.foo = x;
        props.bar = y;`
        var component = <Component {...props} />;
        `

The properties of the object that you pass in are copied onto the component's props.
You can use this multiple times or combine it with other attributes. The specification order is important. Later attributes override previous ones.
        
             ` var props = { foo: 'default' };
             var component = <Component {...props} foo={'override'} />;
            console.log(component.props.foo); // 'override'
            `


***
Spread attributes

***

Shawn learned a lot of things about JSX but when he was reflecting on the previous steps, he came up with another question.
"Mike, as of now we are just passing two props to the App component: headings and changesets. However, tomorrow these props can increase to any number. Passing them one by one would be cumbersome. Especially, when we have to pass some data from the recent changes API directly. It will be hard to a keep track of the structure of the incoming data and pass it accordingly in the props. Is there a better way?"
"Another excellent question, Shawn. True, it might be cumbersome passing a large number of attributes to the component one by one. But we can solve this using the spread attributes."


            ` var props = { headings: headings, changeSets: data, timestamps: timestamps };
             ReactDOM.render(<App {...props } />, 
             document.getElementById('container'));
             `



"In this case, all the properties of object are passed as props to the App component. We...
 another exm:

              addNote(newNote) {
                this.setState({ toDoNotes: [...this.state.toDoNotes, newNote]})
              }
