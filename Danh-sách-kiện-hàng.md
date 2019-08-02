url : localhost:8383/api/v1/danh-sach-kien-hang

type : GET

params : {
   paginator : int
}

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }

success :



{
    "status": 1,
    "package_number": 8,
    "data": [
        {
            "code": "PNO2935904",
            "created_by": "culd",
            "status": "Nhập kho TQ",
            "id": 630,
            "order_id": null,
            "import_warehouse_at": null,
            "export_warehouse_at": null,
            "transporting_at": "2019-07-23 15:42:38",
            "import_warehouse_vn_at": null,
            "waiting_delivering_at": null,
            "export_warehouse_vn_at": null,
            "received_at": "2019-07-23 15:42:38",
            "service": [],
            "order_code": "",
            "time_all": [
                {
                    "Vận chuyển": "15:42 23\/07"
                },
                {
                    "Đã giao hàng": "15:42 23\/07"
                }
            ]
        },
        {
            "code": "PNH2924407",
            "created_by": "culd",
            "status": "Nhập kho TQ",
            "id": 629,
            "order_id": null,
            "import_warehouse_at": null,
            "export_warehouse_at": null,
            "transporting_at": null,
            "import_warehouse_vn_at": null,
            "waiting_delivering_at": null,
            "export_warehouse_vn_at": null,
            "received_at": null,
            "service": [],
            "order_code": "",
            "time_all": []
        },
        {
            "code": "PNH2915743",
            "created_by": "culd",
            "status": "Nhập kho TQ",
            "id": 628,
            "order_id": null,
            "import_warehouse_at": null,
            "export_warehouse_at": null,
            "transporting_at": null,
            "import_warehouse_vn_at": null,
            "waiting_delivering_at": null,
            "export_warehouse_vn_at": null,
            "received_at": null,
            "service": [],
            "order_code": "",
            "time_all": []
        },
        {
            "code": "PNH2905940",
            "created_by": "culd",
            "status": "Nhập kho TQ",
            "id": 627,
            "order_id": null,
            "import_warehouse_at": null,
            "export_warehouse_at": null,
            "transporting_at": null,
            "import_warehouse_vn_at": null,
            "waiting_delivering_at": null,
            "export_warehouse_vn_at": null,
            "received_at": null,
            "service": [],
            "order_code": "",
            "time_all": []
        },
        {
            "code": "PNH2890979",
            "created_by": "culd",
            "status": "Xuất kho VN",
            "id": 626,
            "order_id": 352,
            "import_warehouse_at": null,
            "export_warehouse_at": null,
            "transporting_at": null,
            "import_warehouse_vn_at": null,
            "waiting_delivering_at": null,
            "export_warehouse_vn_at": null,
            "received_at": null,
            "service": [
                {
                    "code": "CHECKING"
                },
                {
                    "code": "CPN"
                }
            ],
            "order_code": "TN8698_59111-HLQN",
            "time_all": []
        }
    ]
}


fail 



'status' => 0,
                'error' => [
                    'message' => $e->getMessage()
                ]
