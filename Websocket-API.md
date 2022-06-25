# FairController

## [[App-Destinations:|Websocket#App---Destinations]]

### /app/info

## [[Private-Destinations:|Websocket#Private---Destinations]]

### /user/queue/info

# AccountController

## [[App-Destinations:|Websocket#App---Destinations]]

### /app/account/login

### /app/account/rename

## [[Private-Destinations:|Websocket#Private---Destinations]]

### /user/queue/account/login

# GameController

## [[App-Destinations:|Websocket#App---Destinations]]

### /app/game/init/{number}

### /app/game/bias

### /app/game/multi

### /app/game/vinegar

### /app/game/promote

### /app/game/autopromote

## [[Topic-Destinations:|Websocket#Topic---Destinations]]

### /topic/game/events

## [[Private-Destinations:|Websocket#Private---Destinations]]

### /user/queue/game/init

### /private/game/events

# ChatController

## [[App-Destinations:|Websocket#App---Destinations]]

### /app/chat/init/{number}

### /app/chat/{number}

## [[Topic-Destinations:|Websocket#Topic---Destinations]]

### /topic/chat/events/{number}

## [[Private-Destinations:|Websocket#Private---Destinations]]

### /user/queue/chat/init

### /private/chat/prompt

# ModerationController

## [[App-Destinations:|Websocket#App---Destinations]]

### /app/mod/chat/init

### /app/mod/ban/{id}

### /app/mod/mute/{id}

### /app/mod/free/{id}

### /app/mod/rename/{id}

### /app/mod/confirm/{id}

### /app/mod/mod/{id}

## [[Topic-Destinations:|Websocket#Topic---Destinations]]

### /topic/mod/chat/events

### /topic/mod/events

## [[Private-Destinations:|Websocket#Private---Destinations]]

### /user/queue/mod/chat/init