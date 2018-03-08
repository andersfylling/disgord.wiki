## Example to retrieve a user
```go
session, err := disgord.NewSession(&disgord.Config{
  Token: os.Getenv("DISCORD_BOT_TOKEN"),
})
if err != nil {
  panic(err)
}

// request a user from the discord REST API
userID := snowflake.NewID(228846961774559232)
user := <- session.User(userID) // sends a request to discord
user1 := <- session.User(userID) // Returns a User object from the cache.

// rate limiting
user2 := <- session.User(snowflake.NewID(1111111)) // Sends a request to Discord REST API
user3 := <- session.User(snowflake.NewID(2222222)) // stopped by ratelimiter: wait for timeout
```

For `user3` it is mentioned that the code waits for a timeout. This timeout is either the ratelimit timeout, or the `http.Client` timeout, which you should specify in the `disgord.Config` unless 10seconds (default) is suitable.
```go
// Setting a maximum wait timeout, before requests are cancelled
session, err := disgord.NewSession(&disgord.Config{
  Token: os.Getenv("DISCORD_BOT_TOKEN"),
  HTTPClient: &http.Client{
    Timeout: time.Second * 5, // max timeout on requests: 5 seconds
  }
})
```

If you want the code to always cancel requests when a ratelimit is hit, set the following configuration:
```go
// Cancels requests on rate limit hit
session, err := disgord.NewSession(&disgord.Config{
  Token: os.Getenv("DISCORD_BOT_TOKEN"),
  CancelRequestWhenRateLimited: true,
})
```

## Async logic
```go

// request a user from the discord REST API
userID := snowflake.NewID(228846961774559232)
userChan := session.User(userID) // sends a request to discord
go func() {
  select {
  case user, ok := <-userChan:
    if user == nil || !ok {
      panic("something went wrong")
    }

    fmt.Println("Username: " + user.Username)
  }
}()
// OUTPUT
// > Username: Podrick
```

![Sequence diagram](https://svgshare.com/i/5q4)

This means that the `user` can either be `nil` or a valid `*User` pointer.