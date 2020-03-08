url : https://nhaphangexpress.com/api/complaint/complaint-detail?complaint_id={ID}

type : GET

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }



`success :

{
    "status": 1,
    "data": {
        "order_status": "Đã đăt cọc",
        "order_code": "MT4305_42779",
        "reason_complaint": "123213",
        "type_complaint": "Thiếu hàng",
        "complaint_status": "Khởi tạo",
        "require_money": "200.000",
        "list_time": [
            "Tạo khiếu nại: 10:22 02/11/2019",
            "Tiếp nhận" : 11:22 02/11/2019
        ]
    }
}

fail : 

{
    'status' => 0,
     'error' => [
                    'message' => String 
                ],
}
`