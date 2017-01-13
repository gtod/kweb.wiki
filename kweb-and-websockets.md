## What is kweb?

My current understanding: kweb is simple client(JavaScript) / server(Kotlin) pair over an HTML 5 WebSocket.  The server sends strings of JS for the client to `eval`.  Theses strings (typically?) mutate the browser DOM and i) change what the user can see and ii) what events will be fired when they click or type.  Said user events are then packaged up and sent back to the server.

The server handles them with async/await from the upcoming Kotlin 1.1.

## My use case

I would want to use kweb for a production website to accept hire car bookings.  I have been building this as an SPA in kotlin, graphql-java, JOOQ on the backend and JavaScript, apollo-client, react on the frontend.

Right now kweb is too new to change course and the booking project must proceed using the current stack.  But is kweb viable for future projects?

## My known unknowns

Donald Rumsfeld's great contribution to idiomatic English.  Things we know that we don't know (very much) about:

### DOM mutation

In the current stack React and it's virtual DOM are dealing with the messy business of mutating the browser's DOM *on our behalf*.  This is react's raison d'être.  With kweb we have to mutate the DOM ourselves.  Now this is probably not a show stopper but is an known unknown for me.  Presumably such functionality wants it's own little library decoupled from the other concerns.

### App state

In the current stack the app state sits in a store managed by apollo client full of the graphql query paths mapped to the received responses.  This store is then (painlessly) rendered in the current view of the app using React.  With kweb this store is going to become a responsibility of the *backend*.  In principal this is no big deal, managing a store in Kotlin should be straight forward.  But again this is a known unknown.  In fact, there might be better ways of organising the backend store and architecture, and course we don't have to use graphql at all now on the backend...

### Connection troubles

WebSockets do not have a great reputation for staying reliably open especially with clients on mobile phones moving about.  By moving away from the request/response AJAX model (which apollo client) uses we open ourselves up to comms problems in our clients that will be hard to diagnose and/or fix.  How robust can the kweb client/server websocket channel be made?  Does it have to be websockets?  Can we have fallback to other comms methods?

See https://news.ycombinator.com/item?id=10816199:

> I've used websockets in several projects now. They are more problematic than I originally thought they would be.
On my current project I'm using server-sent-events (SSE) for single-duplex pushing to the client. I'm using AJAX calls for the other direction. So far the experience has been awesome. Very light-weight and performant. Just a dozen lines of code on the client with no framework.
Caveat: Doesn't work with IE. A polyfill is required. I am very lucky on this project that I don't need to support IE.

Also see https://github.com/fanout/websockhop for a JS library that tries to make websockets more robust.

### The protocol

Rather than composing JS strings on the server and sending them down to the client for `eval` is it sensible to define a messaging protocol that facilitates browser DOM mutation (client) and event communication (server)?  Is that the entire picture of what it would need to do?

### Behaviour on Ctrl-R

When the browser user hits refresh, they are asking the server to server up their page again.  Whatever series of DOM mutations we have gone thru to get them there will have to be redone...  So the server side needs to be organized to handle this gracefully.

## Other potential gotchas (unorganized)

See [WebSockets: caution required](https://news.ycombinator.com/item?id=10811838) and [You might not need a websocket](https://news.ycombinator.com/item?id=8015399).  Some of the issues discussed in both the articles and accompanying hacker news discussions follow.

#### Flaky client websocket connections

Especially over mobile when the user loses their office wifi and reverts to 4G or 3G.  What will happen in kweb?

#### Use Server Sent Events instead

From [You might not need a WebSocket](http://blog.fanout.io/2014/06/24/you-might-not-need-a-websocket/):

> Arnout Kazemier (“WebSuckets”, Primus) recently posed this thought about EventSource: “It’s there. It’s really cool. It has automatic reconnect. It works through proxies […]. And it’s streaming. So why are we not using it?” Good question.

Of course, it's unidirectional...

#### Using https exclusively

Looks like we can use nginx as a [reverse proxy](https://www.nginx.com/resources/admin-guide/reverse-proxy/) for [websockets](https://www.nginx.com/blog/websocket-nginx/) so that needs to be tested.

#### Messaging patterns

See [MessageBus](https://github.com/SamSaffron/message_bus) for a Rails messaging protocol as opposed to using the raw bidirectional websocket.

#### Connections are lower level than AJAX/apollo-client

AJAX requests mean we don't care about TCP/IP, persistent connections, re-connections, timeouts.  By using a websocket directly some of these issues are now back in our face.

#### Writing to a closed websocket can crash your iphone.

This is/was Safari in 2013.  [websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

#### Firefox can create ghost connections when you connects during ws.onclose

[websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

#### Mobile providers block differently

[websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

#### Corporate firewalls block ws ports

Obviated by using HTTPS exclusively?  This is an older issue, I think ws connections are now happy to coexist on port 443...
