If you need to create a link from your server to the html5 Librelio reader, and want to avoid your users to enter credentials again, you can transfer your user credentials to Librelio using session variables. 

Just create a session using DynamoDB (see http://docs.aws.amazon.com/aws-sdk-php/guide/latest/feature-dynamodb-session-handler.html) and use `$_SESSION['user']` and `$_SESSION['pswd']`to store the credentials. 

Then, add the session id when you create a link to the reader, such as `http://reader.librelio.com/pdfreader.html?wapublisher=[publisher]&waapp=[app]&waurl=[issue]&wasession=[sessionid]`
