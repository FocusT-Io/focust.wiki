 1. 443 (standard SSL) -> backend prepared using Symphony PHP. The main part responsible for offering data to frontend  
 2. 1443 -> Port to accept REST call sockets connections for the old LL backend server prepared using C++/qt6. Next will be used for special notifier servers  
 3. 2443 -> LL backend server responsible for getting data from software. Getting data via REST calls done by this port  
 4. 3443 -> This port is used by icon_server. The server is responsible for providing icons for local applications and URLs.  
 5. 4443 -> This port is used to setup the RAW TCP server. This is used to push some data from the software to the backend. Data encription is done extra in the code.  
 6. 5443 -> This port is used to accept REST call in the server for signing FocusT applications. This server is running in real PC (not cloud one) with USB token attached.  