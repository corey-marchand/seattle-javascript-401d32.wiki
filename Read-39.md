# Combine Reducers

## Arguments
   * An object whose values correspond to different reducing functions that need to be combined into 
     one. See the notes below for some rules every passed reducer must follow.

## Returns
   * A reducer that invokes every reducer inside the reducers object, and constructs a state object with the same 
     shape.
   * ex: 
```
export default function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([action.text])
    default:
      return state
  }
}
```

## Tips on how to combine reducers 
  * You can write your own combineReducers that works differently, or even assemble the state object from the 
    child reducers manually and write a root reducing function explicitly, like you would write any other 
    function.
  * You may call combineReducers at any level of the reducer hierarchy. It doesn't have to happen at the top. In 
    fact you may use it again to split the child reducers that get too complicated into independent grandchildren, 
    and so on.
  