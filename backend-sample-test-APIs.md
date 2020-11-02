**Welcome to the code-jammers-backend wiki!**

This wiki will walk you through on how to test all the present APIs in <a href="https://github.com/devcareer/code-jammers-backend" target="_blank">code jammers backend</a> repo.


## Users


1. ### To sign up:<br>
   POST `http://localhost:3000/api/v1/users/signup`

```
{
	"email": "funmi@gmail.com", // you can put your real email.
	"password": "123456",
	"username": "funmibaby"
}
```
A verification email will be sent to your email, open the email and click on the `verify me` button.

2. ### To sign in:<br>
   POST `http://localhost:3000/api/v1/users/signin`

```
{
	"email": "funmi@gmail.com",
	"password": "123456"
}
```