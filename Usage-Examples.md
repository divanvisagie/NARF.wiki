An Example of a simple GET API and a Socket function:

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
		functions : HTTPFunctions,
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