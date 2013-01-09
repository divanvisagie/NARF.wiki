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

	narf.configure( {

		"port" : 8080

	} ).then( narf.startHTTPServer( APIFunctions , function(){

		narf.narfSocketServer( SocketFunctions, connectionHandler );

	} ) );
