
Rest Properties
Rest properties collect the remaining own enumerable property keys that are not already picked off by the destructuring pattern. Those keys and their values are copied onto a new object.
      let { x, y, ...z } = { x: 1, y: 2, a: 3, b: 4 };
      x; // 1
      y; // 2
      z; // { a: 3, b: 4 }
Spread Properties
Spread properties in object initializers copies own enumerable properties from a provided object onto the newly created object.
      let n = { x, y, ...z };
      n; // { x: 1, y: 2, a: 3, b: 4 }


     var props = { foo: 'default' };
     var component = <Component {...props} foo={'override'} />;
     console.log(component.props.foo); // 'override'

pread Attributes
Now you can use a new feature of JSX called spread attributes:
      var props = {};
      props.foo = x;
      props.bar = y;
     var component = <Component {...props} />;
The properties of the object that you pass in are copied onto the component's props.
You can use this multiple times or combine it with other attributes. The specification order is important. Later attributes override previous ones.
     var props = { foo: 'default' };
     var component = <Component {...props} foo={'override'} />;
     console.log(component.props.foo); // 'override'