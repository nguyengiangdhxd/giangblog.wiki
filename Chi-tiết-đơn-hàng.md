url : localhost:8383/api/v1/get-detail-order

type : GET

params : {order_id : int }

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }

data_return

{

                'order_obj' => $order_obj,
                'order_items' => $order_items,
                'order_service' => $order_service,
                'order_service_money' => $data_order_service,
                'user_address' => $user_address,
                'order_history' => $order_obj->orderHistory($order_obj),
                'order_transaction' => $order_transaction,
                'packages' => $package




}