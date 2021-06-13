Parent Namespace: [Networking](https://github.com/Ninjastorm380/Networking/wiki/Networking)

Parent Class: None

Child Namespaces: None

Child Classes: None

Inherits From: [System.Net.Sockets.TCPClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.tcpclient?view=netstandard-2.0)

# Properties

### `Public Property UseBufferedChannels As Boolean`:  
Configures the TCPClient's mode of data transport. Defaults to `True`.  
 + `True`: Use buffered channels for storing data to send, while a separate thread takes charge of flushing data by multiplexing each buffered channel together and sending the results over the underlying network stream. This improves thread safety and reliability, while dropping performance.
 + `False`: Send data across the network stream immediately without storing it. Improves performance, but hurts thread safety and reliability. The optional channel parameter in methods that support it will also be ignored.  

---

### `Public Property BufferFlushRate As Integer`
Configures how frequently (in loops per second) the buffer flush thread checks for work to do. Defaults to 25. Has no effect while `UseBufferedChannels = False`.

---

### `Public ReadOnly Property HasMessage(Optional Channel As Byte = 0) As Boolean`  
If `UseBufferedChannels = True`, checks the selected channel for received data, else checks the underlying network stream.

---

### `Public Shadows ReadOnly Property Connected As Boolean`
Checks the underlying socket and stream to determine if the connection is still alive. Immediately updates the state of the TCPClient before returning, ensuring that the return is always accurate.

---

# Methods

### `Public Sub ActivateChannel(Channel As Byte)`  
Enables a channel for sending and receiving data. Has no effect while `UseBufferedChannels = False`.

---

### `Public Sub DeactivateChannel(Channel As Byte)`
Disables a channel. attempting to disable channel 0 will have no effect, and this method has no effect while `UseBufferedChannels = False`.  
Disabled channels cannot send or receive data, and will instead drop data as it encounters it.  
 
---

### `Public Sub WriteJagged(ByRef input As Byte()(), Optional ByRef Channel As Byte = 0)`
If `UseBufferedChannels = True`, writes the jagged byte array to the selected channel buffer, else writes directly to the network stream.  

---

### `Public Sub ReadJagged(ByRef output As Byte()(), Optional ByRef Channel As Byte = 0)`  
If `UseBufferedChannels = True`, reads a jagged byte array from the selected channel buffer, else reads directly from the network stream.  

---

### `Public Shadows Sub Close()`
Closes the stream, socket, and supporting encryption streams.