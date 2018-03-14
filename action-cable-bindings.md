This is one impressive refactor, so I want to document it here.

Original implementation of ActionCable subscriptions:

**chat.jsx**
```js
import { subscribeTo } from 'util/action_cable_util';

class MainChat extends React.Component {
  // ...

  componentWillMount() {
    // ActionCable initialisation
    App.messages = subscribeTo('MessagesChannel', 'main');
    // define here for proper bindings
    App.messages.received = (data) => {
      const { action, message } = JSON.parse(data);
      this.props[action](message);
    };
  }

  render() {
   // ...
  }
}

const mapDispatchToProps = dispatch => ({
  receiveMessage: (message) => dispatch(receiveMessage(message)),
  deleteMessage: (message) => dispatch(deleteMessage(message)),
  receiveError: (message) => dispatch(receiveError(message))
});

export default connect(
  null,
  mapDispatchToProps
)(MainChat);
```

**action_cable_util.js**
```js
const subscribeTo = (channel, room) => {
  return App.cable.subscriptions.create({ channel, room }, {
    connected: () => console.log('we connected'),
    disconnected: () => console.log('we disconnected'),
    // received: () => define in the Chat component for proper bindings 
    newMessage: function(text) {
      return this.perform('new_message', { text });
    },
    editMessage: function(id, text) {
      return this.perform('edit_message', { id, text });
    },
    deleteMessage: function(id) {
      return this.perform('delete_message', { id });
    }
  });
};

export default subscribeTo;
```

Essentially, what I was doing was defining the basic logic of the ActionCable subscription in isolation, and then adding the `received` method in the context of the component.

I could have equally defined the `received` method in isolation too, and done `App.messages.received = App.messages.received.bind(this);` in the component, but I felt that putting `this.props.action...` in the ActionCable initialising file and hoping I remembered this meant I need to bind to the component's context was much more confusing than explicitly defining and binding the `received` method in the component.

Either way, I was doing this because I believed `App.messages.received` would need access to the `this.props` of the component, because that is where the action creators it needed to call _were_ - specifically, where the action creators were given access to `dispatch`. That's the pattern we had learned with asynchronous ajax calls / thunk action creators.

But the purpose of that pattern was to give a component only its relevant thunk action creators, using `react-redux`'s `connect` to take action creators and give them access to `dispatch`, then stick them into a component's `props`.

So if the reason `App.messages.received` needs access to a component's props is that `props` is the location where `connect` has put the dispatch-bound action creators...
... why not have `connect` put those dispatch-bound action creators elsewhere? Like, say, handing them to the ActionCable initialiser directly?

Well, the way `connect` works is to bundle up those `mapStateToProps` and `mapDispatchToProps` objects and pass them to a component's constructor in a `props` object. 

That is, in code like this:
```js
const mapStateToProps = (state) => ({
  property: functionOf(state),
  ...
})

const mapDispatchToProps = (dispatch) => ({
  actionCreator: () => dispatch(actionCreator()),
  ...
})

connect(mapStateToProps, mapDispatchToProps)(Component);
```

That `connect` call is passing an object that looks like `{ property: {...}, actionCreator: f actionCreator }` as an argument to the Component's constructor. 

So, if I did something like this:
```js
const mapDispatchToProps = (dispatch) => ({
  receiveUser: (user) => dispatch(receiveUser(user)),
  receiveChannel: (channel) => dispatch(receiveChannel(channel)),
  receiveMessage: (message) => dispatch(receiveMessage(message)),
  deleteMessage: (message) => dispatch(deleteMessage(message)),
  receiveError: (message) => dispatch(receiveError(message))
})

connect(null, mapDispatchToProps)(Chat);
```

...then `subscribeTo(this.props)`, called inside `Chat`, would receive an argument object that looked like this:
```js
{
  receiveUser: f dispatch(receiveUser(...)), 
  receiveChannel: f dispatch(receiveChannel(...)),
  receiveMessage: f dispatch(receiveMessage(...)),
  deleteMessage: f dispatch(deleteMessage(...)),
  receiveError: f dispatch(receiveError(...)),
  ...
}
```

...which we could save as `this.actionsMap` - and _then_ we could call `this.actionsMap[action](message)` in the _ActionCable subscription_'s context, instead of `this.props[action](message)` in the _component_'s context.

*But we can do better.* As it turns out, if you don't provide a `mapDispatchToProps` object to `connect`, it will just pass _`dispatch` itself_, as an argument object that looks like `{ dispatch: dispatch }`. So our ActionCable subscription could just hold on to the dispatcher directly. This would maybe let us do something like:
```js
// data = { action: "receiveMessage", message: "..." }
// this.actions = { receiveMessage: f receiveMessage, ... }
const action = this.actions[data.action];
this.dispatch(action(data.message));
```


*But we can do even better than even that.* The only thing that action creators like `receiveMessage` do is return an action object that looks like `{ type: RECEIVE_MESSAGES, messages }` or `{ type: RECEIVE_USER, user }`. That's pretty much what our data object already looks like. 

**What if we just dispatch our data object?**

```js
// chat.jsx
import { connect } from 'react-redux';
import subscriber from 'util/action_cable_util';

class MainChat extends React.Component {
  constructor({ dispatch }) {
    App.subscribeTo = subscriber(dispatch, 'MessagesChannel');
  }

  componentDidMount() {
    App.main = App.subscribeTo('main');
  }

  render() { ... }
}

export default connect()(MainChat);



// action_cable_util.js
const subscriber = (dispatch, channel) => (room) => {
  return App.cable.subscriptions.create({ channel, room }, {
    connected: () => console.log('we connected'),
    disconnected: () => console.log('we disconnected'),
    received: (data) => { 
      const action = JSON.parse(data); // {type: 'RECEIVE_MESSAGE', message: {...} }, etc
      dispatch(action);
    }, 
    newMessage: function(text) {
      return this.perform('new_message', { text });
    },
    editMessage: function(id, text) {
      return this.perform('edit_message', { id, text });
    },
    deleteMessage: function(id) {
      return this.perform('delete_message', { id });
    }
  });
};

export default subscriber;
```


Pretty sweet.