# API

The API-interface can be identified by the `@MessageMapping(value = "/topic/destination")`-Annotations in the Controller Classes.

## FairController

### [[App-Destinations:|Websocket#App---Destinations]]

#### app/info

## AccountController

### [[App-Destinations:|Websocket#App---Destinations]]

#### app/account/login

#### app/account/name

### [[Topic-Destinations:|Websocket#Topic---Destinations]]

### [[Queue-Destinations:|Websocket#Queue---Destinations]]

#### queue

## GameController

### [[App-Destinations:|Websocket#App---Destinations]]

#### app/game/init/{number}

#### app/game/bias

#### app/game/multi

#### app/game/vinegar

#### app/game/promote

#### app/game/autopromote

## ChatController

### [[App-Destinations:|Websocket#App---Destinations]]

#### app/chat/init/{number}

#### app/chat/post/{number}

## ModerationController

### [[App-Destinations:|Websocket#App---Destinations]]

#### app/mod/chat/init

#### app/mod/ban/{id}

#### app/mod/mute/{id}

#### app/mod/free/{id}

#### app/mod/rename/{id}

#### app/mod/confirm/{id}

#### app/mod/mod/{id}