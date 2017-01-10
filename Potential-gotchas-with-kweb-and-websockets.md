## Overview

What I want to do is use kweb for a production website to accept hire care bookings.  I have been building an SPA in kotlin, graphql-java, JOOQ on the backend and JavaScript, apollo-client, react on the frontend.

kweb facilitates writing "most" of what would be built in JS and React above in Kotlin.  It does this by using a websocket to the client which can then directly mutate the browser DOM to create whatever view we want the client to see.  Wiring about JS events to send messages back to the server completes the picture (maybe incomplete in my current understanding) of how kweb should be used to build an SPA.

## Issues

See [WebSockets: caution required](https://news.ycombinator.com/item?id=10811838) and [You might not need a websocket](https://news.ycombinator.com/item?id=8015399).  Some of the issues discussed in both the articles and accompanying hacker news discussions follow.

### Flaky client websocket connections

Especially over mobile when the user loses their office wifi and reverts to 4g or 3G.  What will happen in kweb?  How robust can the kweb client/server websocket channel be made?

### Use Server Sent Events instead

From [You might not need a WebSocket](http://blog.fanout.io/2014/06/24/you-might-not-need-a-websocket/):

> Arnout Kazemier (“WebSuckets”, Primus) recently posed this thought about EventSource: “It’s there. It’s really cool. It has automatic reconnect. It works through proxies […]. And it’s streaming. So why are we not using it?” Good question.

Of course, it's unidirectional...

### Using https exclusively

Looks like we can use nginx as a [reverse proxy](https://www.nginx.com/resources/admin-guide/reverse-proxy/) for [websockets](https://www.nginx.com/blog/websocket-nginx/) so that needs to be tested.

### Messaging patterns

See [MessageBus](https://github.com/SamSaffron/message_bus) for a Rails messaging protocol as opposed to using the raw bidirectional websocket.

### Connections are lower level than AJAX/apollo-client

AJAX requests mean we don't care about TCP/IP, persistent connections, re-connections, timeouts.  By using a websocket directly some of these issues are now back in our face.

### Writing to a closed websocket can crash your iphone.

This is/was Safari in 2013.  [websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

### Firefox can create ghost connections when you connects during ws.onclose

[websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

### Mobile providers block differently

[websuckets (2013)](https://speakerdeck.com/3rdeden/websuckets)

### Corporate firewalls block ws ports

Obviated by using HTTPS exclusively?  This is an older issue, I think ws connections are now happy to coexist on port 443...



