url : https://nhaphang24h.vn/api/v1/change-service-order

type : POST

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }

params : { order_id: int,  service: string(CPN, CHECKING, WOOD_CRATING,CPTK)}

success :

{ "status": 1, "message": "success" }

fail : 'status' => 0, 'message' => String