To do these tests, I used `Postman` tool To test The API of the server.

In this example, I my server `9090` port was binded to port `8011` . 

## `/healthcheck`
To check that everything is working correctly, you can access the following link: 

`http://localhost:<serverport>/healthcheck`

in case everything is good you will see the following output:

![HEALTH](https://github.com/omarmoo5/GoDockerApp/blob/doc/doc/Health.png)

## `POST`
- To add a new row, you have to send a `POST` request to the server.
- The server will add a new row containing an auto-incremented id and the current date & time.

![POST](https://github.com/omarmoo5/GoDockerApp/blob/doc/doc/POST.png)

## `GET`
There was a bug I found while this section as the response wasn't retrieving the rows data. by looking into the code I noticed that the function marshall which takes the struct `row` requires the first letter of each sruct member to be capitalized ,,, 

```GO
type row struct {
	ID        int64     `json:"id"`
	CreatedAt time.Time `json:"createdAt"`
}
```
by modifying the code like this, You can list all the rows of the database by sending a `GET` request to the server.
here's an example of a response from the server:

![GET](https://github.com/omarmoo5/GoDockerApp/blob/doc/doc/GET.png)

## `PATCH`
to update the creation time of any row, you can send `PATCH` request containing the id of the target row. the server will update the creation time of the row to the current date and time. 

![PATCH](https://github.com/omarmoo5/GoDockerApp/blob/doc/doc/PATCH.png)

