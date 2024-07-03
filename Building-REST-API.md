## Endpoint => Get user by id

Requirement
```
GET /users/:id

id int (required) - The id of the user to retrieve

Response 200 => id =1
{
    "id": 1,
    "name": "somkiat",
    "created_date": "2024/07/02 13:00:00"
}

Response 404 => id =2
{
    "message": "user not found"
}

Response 500 => id =3
{
    "message": "Error"
}
```

### Start with ChatGTP


```
As Golang developer, i want to generate code of REST API that develop with go and gin framework from my requirement 
```


```
Generate test case for GET /users/:id with success case, use testify package
```

Let's Go !!
