#### An Example of a simple GET API and a Socket function:
```js
	var narf = require( 'narf' );

	var APIFunctions = {

		GET : {

			loopBack : function ( headers, url, ret ){

				ret( { 'headers' : headers, 'url' : url } );
			}
		}
	};


	var SocketFunctions = {

		updateAll : function( messageData ){

			if( messageData.message ){

				narf.getConnectedClients().forEach( function( connection ){

					connection.send( JSON.stringify( { message : messageData.message } ) );
				});
			}else{
				connection.send( JSON.stringify( { message : '' } ) );
			}
		}
	};

	function connectionHandler( request ){

		return true;
	}

	var narfHttp = new narf.HttpServer().start( 8080 );

	narfHttp.addAPI( {
		functions : APIFunctions,
		datalimit : 1e6
	} );

	narfHttp.on( 'port', function( data ){
		console.log( 'started server on port',data );

		narfHttp.addWebSocket( {
			functions : SocketFunctions,
			request : socketConnectionHandler,
			asc : false,
			protocol : 'echo-protocol'
		} );
	} );
```

#### Socket Client Example
```html
    <!DOCTYPE html>
    <html>
        <head>
            <title>Web Sockets</title>
        </head>
        <body>
            <input id="messageText" type="text" value=""></input>
            <script>
            
                var myInput = document.getElementById( 'messageText' );

                var lastMessage;

                function attachTextListener(input, func) {
                    if (window.addEventListener) {
                        input.addEventListener('input', func, false);
                    } else
                        input.attachEvent('onpropertychange', function() {
                        func.call(input);
                    });
                }

                window.WebSocket = window.WebSocket || window.MozWebSocket

                var connection = new WebSocket( 'ws://localhost:8080' );

                connection.onopen = function(){
                    //connection opened
                    console.log( 'connection open' );

                   
                    attachTextListener(myInput, function() {

                        console.log(myInput.value);
                        
                        connection.send( JSON.stringify( { serverfunction : 'updateAll', message : myInput.value } ) );
                    });
                };

                connection.onerror = function(){
                    //connection error
                };

                connection.onmessage = function( message ){

                    console.log('Recieved message from server: ' );
                    console.log( message );

                    var dataObject = JSON.parse( message.data );
            
                    if(myInput.value != dataObject.message && dataObject.message != lastMessage){
                        myInput.value = dataObject.message;
                        lastMessage = dataObject.message;
                    }
                }

                connection.ondata = function( data ){

                    console.log( data );
                }
            </script>
        </body>
    </html>
```