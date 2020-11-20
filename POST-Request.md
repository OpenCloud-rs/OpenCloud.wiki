# POST /api/file/{path}

Header: 
Token: [TokenFrom /api/user/login]

Url Argument:
No Arg

***

# GET /api/user/create

Body: Json {
  name: String
  email: String
  password: String
}

Response: String -> Token