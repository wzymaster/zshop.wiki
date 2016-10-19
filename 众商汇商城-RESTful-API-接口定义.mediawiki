*作 者:  Leo Wu
*创建日期: 2016年8月18日
*最近更新: 2016年9月20日


此文档是众商汇商城应用服务器API接口说明文档，目前仅支持商户和代理商应用的手机APP服务。将来将会有更多模块加入. 

==H5登录接口==
测试链接： http://bak.zjzshsc.com/mobile/app/app_login.php?user_name=xxxxx&password=yyyyy  

请求：

POST  

Content-Type: application/json 

{  
   "user_name":          // 会员名   
   "enc_password":       // 用户输入的密码进行MD5加密后的密文  
}  

==手机验证码API==
测试链接：http://bak.zjzshsc.com/mobile/app/app_order.php

请求：

HTTP HEADER 

'AUTH-TOKEN: {token}'  

POST   
Content-Type: application/json 

{  
   "username":          // 会员名   
}  


HTTP_200_ACCEPTED  

{  
   "status":  {
      "code":       // 如果成功，返回 0，-1
      "message":    // 
    }
    "data": { 
         "user_id":  
         "code": 
         "send_time":
    }  
}

==HTTP 状态回执码==

HTTP_200_OK

HTTP_201_CREATED

HTTP_202_ACCEPTED  

HTTP_400_BAD_REQUEST  

HTTP_401_UNAUTHORIZED  

HTTP_403_FORBIDDEN  

HTTP_404_NOT_FOUND

HTTP_500_INTERNAL_SERVER_ERROR  


=以下接口测试链接：http://139.196.155.84:9292=
==1. 用户登录==
请求：

POST   /admin/login

Content-Type: application/json

{
  "username":              // 会员号
  "enc_password":              // 登录密码MD5加密后的密文
  "device": {     
              "app_ver":      // APP版本号
              "installation_id": // APP安装标识，规则参考“IPHONE-IID_YYYY-MM-DD_HH-MM-SS”
              "os_ver":       // iOS 或者 android版本号
              "location":     // 登录时的经纬度， 比如 "90.091, -120.123"
            }
}

回执：

HTTP_200_ACCEPTED  

{  
  
   "status":  {
      "code":       // 如果成功，返回 0，-1, -2
      "message":    // 如果返回 '-1', "用户名或密码不正确，登录失败，请重试！" 
                    // 如果返回 '-2', "目前此APP仅支持商户或代理商登录，普通用户请使用微信公众号提供的各项服务！"
    }
    "data": {
           "token":           // 临时授权码
           "profile": {
               "user_id":     // 会员ID
               "user_name":   // 会员号
               "basic": {     // 基本信息
                           "legal_name":       // 真实姓名
                           "national_id":      // 身份证号
                           "member_type":        // 会员类型
                           "pay_points":       // 积分
                           "user_money":       // 余额
                           "sum_money":       // 积分点
                           "region": {         // 所在区域
                                   "province": // 省份
                                   "city":     // 城市
                                   "district": // 地区
                            },
                            "address":         // 详细地址
                            "mobile_phone":           // 手机号码
                            "parent_user":        // 分享人
                            'shop': {
                                 "admin":   // 联系人
                                 "region_id":      // 地区ID
                                 "phone":          // 商户联系方式
                            },
                            'agency':  {
                                 "region_id":      // 地区ID
                            }
                 }
                 "bank": {     // 银行信息
                      "account":          // 银行账号
                      "name":             // 开户银行 
                      "branch":           // 开会分行银行全称
                 }
           }
      }
} 


==2. 用户退出==
请求：

POST   /admin/logout

Content-Type: application/json

{
   "user_id":           // 会员号 
   "token":             // 临时授权码
}

回执：

HTTP_202_ACCEPTED  


==3. 商户-会员查询==
请求：

HTTP HEADER  
  
'AUTH-TOKEN: {token}'

POST  /admin/user

{
   "request_user_id":    // 发起查询的会员号
    "user_name":         // 需要查询的会员号
}

回执：

HTTP_202_ACCEPTED  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，
                      // 否则返回 -1, 未找到会员
                      //         -2， 会员权限不够 
       "message":     // 如果返回 '-1'， "会员未发现！"
                      // 如果返回 '-2'， "会员权限不够！"
    }，
    "data": {
             "user_name":      // 会员昵称
             "name":     // 真实姓名
             "user_money":   // 账户余额
             "pay_points":    // 账户积分
      }
}

==4. 商户-业绩查询==  
请求：

HTTP HEADER   

'AUTH-TOKEN: {token}'

POST  /shops/:id/orders

{
    "start_time":          //  查询起始时间 "YYYY-MM-DD"
    "end_time":            //  查询结束时间 "YYYY-MM-DD"
}


回执：

HTTP_202_ACCEPTED  

{ 
   "status":  {
        "code":        // 如果成功，返回 0，否则返回 -1 
        "message":     // "提交失败" 或者
                       // "提交成功！" 或者 其他信息
    },
    "data": {
             "shop_id":      // 商户号
             "orders_count":     // 订单数
             "orders_sum":       // 订单总额
             "orders": [
                 { 
                    "user_id":    // 会员号
                    "order_sn":   // 订单编号
                    "add_time":   // 下单时间
                    "sum":        // 订单总额
                    "pay_method": // 支付方式
                    "status":     // 订单状态
                  }
               ...
             ]
      }
}


==5. 商户-线下订单提交==
请求：

HTTP HEADER   

'AUTH-TOKEN: {token}'

POST  /shops/:id/order/new

Content-Type: application/json  

{  
    "installation_id":  //APP安装标识
    "user_name":       // 会员名
    "shop_id":       // 商户号
    "products": [    // 商品详细清单
           {
              "name":      // 商品名称
              "price":     // 商品单价
              "unit":      // 商品数量
              "note":      // 商品备注
           }
           ...
     ]
     "pay_points":         // 积分支付
     "user_money":         // 余额支付 
     "order_sum":          // 交易总额 
     "pay_type":           // 营销模式
                           // 1 - 10%, 2 - 20%, 3- 30%
     "is_money":           // 现金交易
                           // 1 - 选中， 0 - 未选
}  

回执：  

HTTP 202 ACCEPTED  

{  
  "status":  {
      "code":        // 如果成功，返回 0，否则返回 -1 
      "message":     // "余额不足，请充值后重试！" 或者
                     // "提交成功！"
    },
    "data": {}
} 

==6. 商家类型查询==
请求：

HTTP HEADER中包含   

'AUTH-TOKEN: {token}'

GET  /metadata/categories

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": { 
            "categories":  [
                {
                    "id":         // 商家种类号
                    "name":       // 商家种类名称 
                }
                ...
             ]
     }  
}

==7. 地域查询==
请求：

HTTP HEADER中包含   

'AUTH-TOKEN: {token}'

GET  /metadata/regions

回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": { 
            "regions":  [
                {
                    "region_id":       // 地区号
                    "parent_id":       // 从属地区号
                    "region_name":     // 地区名字
                    "region_type":     // 是否非国家地区类型
                                       // false if region_id = 1
                                       // true if others
                    "agency_id":       
                }
                ...
             ]
     }  
}

==8. 代理商-商户列表查询==
请求：

HTTP HEADER   

'AUTH-TOKEN: {token}'

POST  /agencies/:id/shops

{
    "start_time":          //  查询起始时间 "YYYY-MM-DD"
    "end_time":            //  查询结束时间 "YYYY-MM-DD"
}


回执：

HTTP 200 OK  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": { 
            "agency_id":       // 代理商号
            "shops_count":     // 商户总数
            "shops":  [
                {
                    "user_id":         // 会员号
                    "shop_name":       // 商户名称 
                    "apply_datetime":  // 申请时间
                    "audit_datetime":  // 审核时间
                    "audit_state":     // 审核状态
                }
                ...
             ]
     }  
}


==9. 代理商-业绩订单查询==
请求：

HTTP HEADER中包含   

'AUTH-TOKEN: {token}'

POST  /agencies/:id/orders 

{
    "start_time":          //  查询起始时间 "YYYY-MM-DD"
    "end_time":            //  查询结束时间 "YYYY-MM-DD"
}


回执:

HTTP 202 ACCEPTED  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": {
        "agency_id":        // 代理商号
        "orders_count":     // 订单总数
        "orders_sum":       // 订单总额
        "orders":  [
            {
                "series_no":          // 订单号
                "add_time":           // 订单时间
                "sum":                // 订单金额
                "user_name":          // 购买会员
                "shop_name":          // 店铺名称
                "state":              // 订单状态
            }
            ...
         ]
    }
}  

==10. 代理商-大订单查询==
请求：

HTTP HEADER中包含   

'AUTH-TOKEN: {token}'

POST  /agencies/:id/large_orders 

{
    "start_time":          //  查询起始时间 "YYYY-MM-DD"
    "end_time":            //  查询结束时间 "YYYY-MM-DD"
}


回执:

HTTP 200 ACCEPTED  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "查询失败，请稍后重试！" 或者
                      // "查询成功！"
    },
    "data": {
        "agency_id":        // 代理商号
        "orders_count":     // 大订单总数
        "orders_sum":       // 大订单总额
        "orders":  [
            {
                "series_no":          // 订单号
                "add_time":           // 订单时间
                "sum":                // 订单金额
                "shop_name":          // 店铺名称
                "state":              // 订单状态
            }
            ...
         ]
    }
}

==11. 代理商-大订单审核==
请求：

HTTP HEADER中包含   

'AUTH-TOKEN: {token}'

POST  /agencies/:id/large_order/audit 

{
    "installation_id":          // APP安装唯一标识           
    "order": {
                "series_no":          // 订单号
                "state":              // 订单状态
                                      // 0 - 交易取消， 1 - 交易成功
                                      // 2 - 区域代理审核， 3 - 系统审核， 4 - 区域审核驳回， 5 - 系统审核驳回
    }
}


回执:

HTTP 200 ACCEPTED  

{ 
   "status":  {
       "code":        // 如果成功，返回 0，否则返回 -1 
       "message":     // "操作失败，请稍后重试！" 或者
                      // "操作成功！"
    },
    "data": {}
}  