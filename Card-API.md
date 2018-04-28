## Order Create
> all methods accept content-type: "application / json"
id - send 0
city - city name

`  {
"order": {
          "id": 0, 
          "address": {
            "id": 0, 
            "city": "spb", // city name
            "apartment": "1", // apartment
            "street2": "1", // do not need to fill, but must send
            "countryId": 1, // id of the selected country
            "street": "1", // street
            "stateId": 1, // send empty
            "zipCode": "1" // index
          },
      "orderLines": [// line of the order - there will be one piece
              {
          "id": 0, // send 0
          "orderId": 0, // send 0
          "productId": 4 // selected map
        }
      ],
      "partnerId": 7, // client's id
      "shipperId": 1, // id of the selected delivery method
      "managerId": 0, // send 0
      "status": "string", // send, but you can not fill in
      "orderStatus": 0 // send 0
    },
    "srcWalletNumber": "W / 05880709" // selected purse for payment of the order
    }` 