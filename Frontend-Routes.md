# User-facing routes
## Log in modal

On any page displays a log in modal form

* `[POST] /login`


## Sign up modal

On any page displays a sign up modal form

* `[POST] /signup`

## Home
* `[GET]` ```/```

Home page that shows the two cards for actions a user can take and user auth buttons at the top
![Home and Auth](https://github.com/PotatoAim11518/potato_exchange/blob/main/potato_exchange.wiki/home_and_auth.png?raw=true)

## Meeting hosting and joining
* `[GET]` `[POST]` ```/host``` ___________________________________________ `[GET]` ```/join```

![Host and Join](https://github.com/PotatoAim11518/potato_exchange/blob/main/potato_exchange.wiki/host_and_join.png?raw=true)

## Meeting Rooms
* `[GET]` `[PATCH]` `[DELETE]` ```/meeting/:meeting_id```

* `[GET]` `[POST]` ```/chat/:meeting_id```

![Meeting Rooms](https://github.com/PotatoAim11518/potato_exchange/blob/main/potato_exchange.wiki/meeting_rooms.png?raw=true)
