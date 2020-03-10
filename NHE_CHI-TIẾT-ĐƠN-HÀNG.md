url : https://nhaphangexpress.com/api/order/get-order-detail?order_id={ID}

type : GET

header : { Authorization:Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODM4M1wvYXBpXC9sb2dpbiIsImlhdCI6MTU2MzUwNzA5MiwiZXhwIjoxNTYzNTEwNjkyLCJuYmYiOjE1NjM1MDcwOTIsImp0aSI6Ik5XaHNpMG5lcGZ2SkJJVWciLCJzdWIiOjU0LCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.Oc9y9fdNR_B91v2p-_33qCK5uJouNMUxNNMX-nm5h6M }



success :

{
    "status": 1,
    "data_order": {
        "order_obj": {
            "code": "MT4305_43081",
            "order_id": 486,
            "order_status": "BOUGHT",
            "avatar": "https://gd2.alicdn.com/imgextra/i1/0/TB1Qu5UGVXXXXcYaXXXXXXXXXXX_!!0-item_pic.jpg_150x150.jpg",
            "total_order_item": 4,
            "order_weight": 0,
            "number_product": 4,
            "customerPaymentMoney": "-232",
            "customerPaymentedMoney": "-232",
            "moneyComBack": "232",
            "orderWithOutMoney": "0",
            "withOutMoney": "0",
            "status_show": "Đã mua",
            "status": "BOUGHT",
            "created_show": "17:49 01/11/2019",
            "show_button": false,
            "vip": 0,
            "domestic_shipping_fee": null,
            "buying_service": 0,
            "check_service": 0,
            "wood_crating": 0
        },
        "order_items": [
            {
                "id": 1783,
                "item_id": "44161505718",
                "order_id": 486,
                "user_id": 95,
                "title": "超喜欢 春秋水洗磨白做旧抽绳小脚运动裤休闲哈伦裤女 两件包邮",
                "title_translated": "超喜欢 春秋水洗磨白做旧抽绳小脚运动裤休闲哈伦裤女 两件包邮",
                "link": "https://item.taobao.com/item.htm?id=44161505718",
                "image": "//gd2.alicdn.com/imgextra/i1/0/TB1Qu5UGVXXXXcYaXXXXXXXXXXX_!!0-item_pic.jpg_150x150.jpg",
                "comment": null,
                "comment_admin": null,
                "property": "XL;水洗黑色--预售90天;-20518:28317;1627207:5932419141;",
                "property_translated": "XL;水洗黑色--预售90天;",
                "location_sale": "上海",
                "price": 58,
                "price_promotion": 58,
                "price_table": null,
                "order_quantity": 4,
                "checking_quantity": null,
                "receiver_quantity": null,
                "step": 1,
                "require_min": 0,
                "stock": 67,
                "site": "taobao",
                "created_at": "2019-11-01 17:49:03",
                "updated_at": "2019-11-01 17:49:03"
            }
        ],
        "order_service": [],
        "order_service_money": [],
        "user_address": {
            "id": 55,
            "user_id": 95,
            "district_id": 63,
            "province_id": 52,
            "detail": "12",
            "note": "12",
            "reciver_name": "12",
            "reciver_phone": "12",
            "reciver_warehouse": "HN",
            "is_default": 1,
            "is_order": 1,
            "is_delete": 0,
            "created_at": "2020-03-10 09:16:09",
            "updated_at": "2020-03-10 09:16:09"
        },
        "order_history": {
            "waiting_deposited_at": "Chờ đặt cọc",
            "deposited_at": "Đã đặt cọc",
            "waiting_bought_at": "Chờ mua hàng",
            "bought_at": "Đã mua"
        },
        "order_transaction": [
            {
                "id": 1235,
                "user_id": 95,
                "state": "COMPLETED",
                "transaction_code": "201911011750468872",
                "transaction_type": "ORDER_DEPOSIT",
                "transaction_sub_type": null,
                "amount": 0,
                "ending_balance": 447821.6,
                "created_by": 95,
                "object_id": "486",
                "object_type": "ORDER",
                "transaction_detail":""
                "transaction_note": "Đặt cọc đơn hàng MT4305_43081",
                "type": null,
                "bank": null,
                "location": null,
                "checksum": null,
                "created_at": "2019-11-01 17:50:46",
                "updated_at": "2019-11-01 17:50:46"
            },
            {
                "id": 1261,
                "user_id": 95,
                "state": "COMPLETED",
                "transaction_code": "201912221858328308",
                "transaction_type": "ORDER_REFUND",
                "transaction_sub_type": null,
                "amount": 232,
                "ending_balance": 448053.6,
                "created_by": 1,
                "object_id": "486",
                "object_type": "ORDER",
                "transaction_note": "Trả lại tiền cho đơn hàng MT4305_43081",
                "type": null,
                "bank": null,
                "location": null,
                "checksum": null,
                "created_at": "2019-12-22 18:58:32",
                "updated_at": "2019-12-22 18:58:32"
            }
        ],
        "packages": []
    }
}

fail : 

{
    'status' => 0,
     'error' => [
                    'message' => String 
                ],
}
