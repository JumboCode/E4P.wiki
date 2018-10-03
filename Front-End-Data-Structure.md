The admin and index front-ends both have to save and update a conversation state. This page will document the data structure that will save that state.

The user front-end contains one chat, so it is represented by an array of messages and who sent them, which we call the message_stream:
```
message_stream: [{ admin: Boolean, message: String }]
```
Alternatively:
```
message_stream: [ { role: 'admin' | 'user', message: String } ]
```

The admin front-end can contain multiple chats, each of which is identified by a specific user:
```
chats: [ { user: string, chat: message_stream } ]
```

