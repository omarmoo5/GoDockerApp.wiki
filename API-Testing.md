To do these tests, I used `Postman` tool To test The API of the server.

In this example, I my server `9090` port was binded to port `8011` . 

## `/healthcheck`
To check that everything is working correctly, you can access the following link: 

`http://localhost:<serverport>/healthcheck`

in case everything is good you will see the following output.

## `POST`
- To add a new row, you have to send a `POST` request to the server.
- The server will add a new row containing an auto-incremented id and the current date & time.

## `GET`
You can list all the rows of the database by sending a `GET` request to the server.
here's an example of a Get response from the server:

## `PATCH`
to update the creation time of any row, you can send `PATCH` request containing the id of the target row. the server will update the creation time of the row to the current date and time. 

