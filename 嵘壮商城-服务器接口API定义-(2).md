*作 者:  Leo Wu
*创建日期: 2017年1月2日
*最近更新: 2017年1月2日


** 此文档是嵘壮商城-服务器API接口说明文档(2)，之前众商汇提供的API接口保持不变，如果有更新，请参考原链接
** 新增的接口主要以产品信息的抓取，用户购买以及交易为主。 

==21a.会员购物车查询==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

GET  /users/:id/carts

** id 代表用户的会员ID(user_id)

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": { 
         "carts":  [
            {
                "rec_id":             // 购物车记录ID
                "goods_id":           // 商品ID
                "goods_sn":           // 商品货号
                "goods_name":         // 商品名称
                "market_price":       // 商品市场价格
                "goods_price":        // 商品售价
                "goods_number":       // 商品数量
                "goods_attrs": [        // 
                      {
                         "id":         // 属性编号
                         "name":       // 属性名称
                         "value":      // 选中的属性值
                      }     
                 ],
               }，
               ...
         ]
    }
}


==21b.会员购物车详情查询==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

GET  /users/:id/carts/:rec_id

** id 代表用户的会员ID(user_id)
** rec_id 购物车记录ID

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": { 
                "rec_id":             // 购物车记录ID
                "goods_id":           // 商品ID
                "goods_sn":           // 商品货号
                "goods_name":         // 商品名称
                "market_price":       // 商品市场价格
                "goods_price":        // 商品售价
                "goods_number":       // 商品数量
                "goods_attrs": [        // 
                      {
                         "id":         // 属性编号
                         "name":       // 属性名称
                         "value":      // 选中的属性值
                      }
                 ...  
                 ]
    }
}

==22.会员添加商品到购物车==

注意：商品属性未选择的情况下，不允许添加到购物车中

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

POST  /users/:id/cart

** id 代表用户的会员ID(user_id)

{
    "goods_id":           // 商品ID
    "goods_number":       // 商品数量
    "market_price":       // 商品市场价格
    "goods_price":        // 商品本店售价
    "goods_attrs": [        // 
         {   
            "id":         // 属性1编号,即 'goods_attr_id' 
            "name":       // 属性1名称
            "value":      // 属性1选中的值
         }，
         {   
            "id":         // 属性2编号, 即 'goods_attr_id' 
            "name":       // 属性2名称
            "value":      // 属性2选中的值
         }，
         ...
     ]
}

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": { 
        "rec_id":   //购物车记录ID 
    }
}


==23.会员更改购物车中商品==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

POST  /users/:id/cart/:rec_id

** id 代表用户的会员ID(user_id)
** rec_id 代表购物车记录ID

{
    "goods_number":       // 商品数量
    "goods_attrs": [        // 
         {   
            "id":         // 属性1编号, 即 'goods_attr_id' 
            "name":       // 属性1名称
            "value":      // 属性1选中的值
         }，
         {   
            "id":         // 属性2编号, 即 'goods_attr_id' 
            "name":       // 属性2名称
            "value":      // 属性2选中的值
         }，
         ...
     ]
}

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {}
}


==24.会员删除购物车中商品==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

DELETE  /users/:id/carts

** id 代表用户的会员ID(user_id)

{
    "rec_ids":  [          // 代表购物车记录ID
         {   "id":         // 记录ID编号1 }，
         {   "id":         // 记录ID编号2 }，
         ...
     ]
}


回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {}
}


==25.会员线上订单查询==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

GET  /users/:id/order/query?order_status=xxx&shipping_status=xxx&pay_status=xxx&limit=xxx&offset=yyy

** id 代表用户的会员ID(user_id)
** 如果未指明订单状态order_status,将返回所有订单。 订单的状态;0 未确认,1 确认,2 已取消,3 无效,4 退货
** 如果未指明订单配送状态shipping_status,将返回所有订单。 商品配送情况;0未发货,1已发货,2已收货,4退货
** 如果未指明订单支付状态pay_status,将返回所有订单。 支付状态;0未付款;1付款中;2已付款

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {
      "orders_count":         // 订单总数
      "orders": [
        {
          "order_sn":         // 订单编号
          "order_status":     // 订单状态
          "shipping_status":  // 订单配送状态
          "pay_status":       // 订单支付状态
          "total_amount":     // 订单总额=商品总额+配送费用
          "add_time":         // 订单生成时间
          "confirm_time":     // 订单确认时间
          "goods":  [
            {
               "goods_id":     // 商品ID
               "goods_name":   //
               "rec_id":       // 购物车记录ID
               "goods_number": // 商品数量
               "market_price":       // 市场价格
               "goods_price":        // 本店销售价格
               "img_url":          // 产品缩略图
            },
           ...
           ]
         }
         ....
       ]
     }
}


==26.会员线上订单详情查询==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

GET  /users/:id/order/:order_sn/details

** id 代表用户的会员ID(user_id)
**  order_sn 代表订单编号

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {
          "order_sn":         // 订单编号
          "order_status":     // 订单状态
          "shipping_status":  // 订单配送状态
          "pay_status":       // 订单支付状态
          "consignee":        // 收货人的姓名
          "province_id":      // 收货人的省份
          "city_id":          // 收货人的城市
          "district_id":      // 收货人的地区
          "address":          // 收货人的详细地址
          "zipcode":          // 收货人的邮编
          "tel":              // 收货人的电话
          "mobile":           // 收货人的手机
          "email":            // 收货人的Email
          "shipping_name":    // 用户选择的配送方式的名称
          "shipping_fee":     // 配送费用
          "goods_amount":     // 商品的总金额
          "money_paid":       // 已付款金额
          "order_amount":     // 应付款金额
          "integral_money":   // 使用积分金额
          "confirm_time":     // 订单确认时间
          "pay_time":         // 订单支付时间       
           "goods":  [
            {
               "goods_id":           // 商品ID
               "goods_name":         // 商品名称
               "rec_id":             // 购物车记录ID
               "goods_number":       // 商品数量
               "market_price":       // 市场价格
               "goods_price":        // 本店销售价格
               "img_url":            // 商品缩略图一张
               "goods_attr":         // 购买该商品时所选择的属性字符串，取到后显示即可，如“尺寸:34 颜色:绿色”
               "goods_attr_id":      // 商品属性ID，用逗号间隔的字符串，如 "1172, 1178"
            },
            。。。
          ]
     }
}


==27.会员确认提交线上订单==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

POST  /users/:id/order/checkout

** id 代表用户的会员ID(user_id)
** 注意： 从购物车中结算，然后确认提交前，需要重新抓取一次商品详细信息，特别是市场价格和本店售价，供用户进行确认，即 ‘market_price’ 和 ‘goods_price’，因为可能物品价格在确认前已经发生了变化。
                                     
{
    "address_id":       // 用户选择的送货地址ID
    "postscript ":      // 订单附言,由用户提交订单前填写
    "referer":          // 订单的来源,请使用INSTALLATION_ID
    "goods_amount":     // 商品总额
    "shipping_fee":     // 配送费用
    "rec_id": []        // 购物车记录ID数组
    "pay_points_amount":    // 账号积分支付额
    "user_money_amount":    // 账户现金支付额
}


回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": { 
        "order_sn":      // 线上订单号
    }
}


==28.会员线下订单详情==

请求：

HTTP Header 包含：

'AUTH-TOKEN: {token}'

GET  /users/:id/orderline/:order_sn/details

** id 代表用户的会员ID(user_id)
**  order_sn 代表订单编号

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {
          "order_state":      // 订单状态, 1 - 完成， 0 - 未完成
          "add_time":         // 订单生成时间
          "order_cash":       // 账户余额支付
          "order_integral":   // 账户积分支付
          "cash_money":       // 现金支付
          "order_sum":        // 订单总额
          "order_charge":     // 订单服务费
          "shop_name":        // 商铺名称
          "county_name":      // 归属区域名称
          "goods":  [
            {
              "name":      // 商品名称
              "price":     // 商品单价
              "unit":      // 商品数量
              "note":      // 商品备注
            }
            ...
           ]
        }
     }
}
