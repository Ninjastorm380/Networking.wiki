Here's a quick little tutorial to get your first server and client projects up and running. (Note: Download the latest Networking.dll file [here](https://github.com/Ninjastorm380/Networking/releases/latest)).

### Client Project Instructions

 1:) Reference Networking.dll in your client project.

 2:) Create a new class called Client in your client project and have it inherit Networking.ClientBase.

 3:) Override 'Protected Friend Sub Run(Client as Networking.TCPClient)' inside class Client.

 4:) Add a loop that runs while Client.Connected is equal to true in 'Protected Friend Overrides Sub Run(Client as Networking.TCPClient)'.

 5:) _**-Optional-**_ Declare a Networking.ThreadLimiter called Limiter just outside your loop and add Limiter.Limit to the inside of your loop. This governor will keep your loop from spinning freely and eating CPU cycles.

 6:) _**-Optional-**_ Add a handler for the Reconnected event to handle ungraceful disconnections.

 7:) Add logic code for listening and responding to server messages. Use boolean Function Client.HasMessage(Optional Channel As Byte = 0) to check for server messages, Sub Client.ReadJagged(Output as byte()(), Optional Channel As Byte = 0) to receive a message from the server, and Sub Client.WriteJagged(Input as byte()(), Optional Channel As Byte = 0) to send a message to the server.

 8:) Enjoy your new client class. Use Client.Connect(Endpoint as Net.IPEndpoint) to connect to your server and Client.Disconnect() to disconnect from your server.

### Server Project Instructions

 1:) Reference Networking.dll in your server project.

 2:) Create a new class called Server in your server project and have it inherit Networking.ServerBase.

 3:) Override 'Protected Friend Sub Run(Client as Networking.TCPClient)' inside class Server.

 4:) Add a loop that runs while Client.Connected is equal to true and ServerBase.Online is equal to true in 'Protected Friend Overrides Sub Run(Client as Networking.TCPClient)'.

 5:) _**-Optional-**_ Declare a Networking.ThreadLimiter called Limiter just outside your loop and add Limiter.Limit to the inside of your loop. This governor will keep your loop from spinning freely and eating CPU cycles.

 6:) _**-Optional-**_ Add handlers for ServerBase.ServerStopped and ServerBase.ServerStarted to help with working with things like server settings

 7:) Add logic code for listening and responding to client messages. Use boolean Function Client.HasMessage(Optional Channel As Byte = 0) to check for client messages, Sub Client.ReadJagged(Output as byte()(), Optional Channel As Byte = 0) to receive a message from the client, and Sub Client.WriteJagged(Input as byte()(), Optional Channel As Byte = 0) to send a message to the client.

 8:) Enjoy your new server class. Use Server.Start(Endpoint as Net.IPEndpoint) to start your server and begin listening for clients, and Server.Stop() to shutdown the server and stop listening for clients.