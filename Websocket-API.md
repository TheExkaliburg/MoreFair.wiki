# This will only be accurate from the point of the roundRework and onward

# Connection

To connect to the Websocket of Fair Game we use the Stomp over SockJS approach that goes natively with Spring. For this, the client needs to connect to the /fairsocket api.

```js
import SockJs from "sockjs-client";
import Stomp from "stomp-websocket";

let connection = "https://fair.kaliburg.de/fairsocket";
let socket = SockJs(connection);
let stompClient = Stomp.over(socket);

stompClient.connect({},() => connectCallback(), () => disconnectCallback());
```

After the connection, the client subscribes to destinations on the client side. These destinations are broadly split up in 3 categories.

### Queue - Destinations
These destinations start with `/queue/...`, and generally identify that the server privately sends information back to the user. Generally these either natively identify the user by their UserPrincipal, or get identified by their account-uuid to send private events.

### Topic - Destinations
These destinations start with `/topic/...`, and generally identify that the server openly broadcasts information to all users. For example, the ladder-heartbeat and new chat-messages. But while the client subscribes to the destination, the TopicSubscriptionInterceptor can check the prerequisites for that topic and deny the user access by canceling the subscription. 

### App - Destinations
These destinations start with `/app/...`, and identify that the server accepts messages here. This means that the user cannot subscribe and listen to these destinations, but send information to them, like chat-messages or game-events.

For better understanding i recommend the entire chapter 4.4 of the Spring Web socket documentation, but specifically [4.4.5 Flow of Messages](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#websocket-stomp-message-flow).

# Messages

<img src="https://user-images.githubusercontent.com/34279353/170174816-1537b787-fca7-4690-9370-fec2f60399e5.png" width="600"/>


### WSMessage

Generally the API takes one type of Messages that's called a WSMessage. The WSMessage can have be #

### WSMessageAnswer

# API

The API-interface can be identified by the `@MessageMapping(value = "/topic/destination")`-Annotations in the Controller Classes.

## FairController

### /info



