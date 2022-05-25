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

After the connection, the client subscribes to Topics on the Client side. These topics are broadly split up in 2 categories.

### Queue - Topics
These topics start with `/queue/...`, and generally identify that the server privately sends information back to the user. Generally these either natively identify the user by their UserPrincipal, or get identified by their account-uuid to send private events.

### Topic - Topics
These topics start with `/topic/...`, and generally identify that the server openly broadcasts information to all users. For example, the ladder-heartbeat and new chat-messages. But while the client subscribes to the topic, the TopicSubscriptionInterceptor can check the prerequisites for that topic and deny the user access by canceling the subscription. 

# FairController

