Welcome to the tweet-demo wiki!

# crear usuario
`
curl --location 'http://localhost:8080/ms-tweet-uala/users' \
--header 'Content-Type: application/json' \
--data '{
    "name":"tet4",
    "user_name":"dulkan4"
}'
`


# crear tweet

`
curl --location 'http://localhost:8080/ms-tweet-uala/tweet' \
--header 'x-user-id: 677b30af5c21c84c835cf484' \
--header 'Content-Type: application/json' \
--data '{
    "content":"prueba de test2"
}'
`

# seguir usuario
`
curl --location --request POST 'http://localhost:8080/ms-tweet-uala/users/follow/677bf2b614c2713c991e2d5b' \
--header 'X-User-ID: 677afd5292a4c90a74c2f957'
`

# seguir usuario
`
curl --location 'http://localhost:8080/ms-tweet-uala/tweet/time-line/by/week?start_date=2025-01-06T01%3A42%3A02.877Z' \
--header 'x-user-id: 677afd5292a4c90a74c2f957'
`

