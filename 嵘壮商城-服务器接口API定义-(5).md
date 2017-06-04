*作 者:  wzymaster
*创建日期: 2017年6月4日 
*最近更新: 2017年6月4日 


** 此文档是嵘壮商城-服务器API接口说明文档(5)，APP 3.0 新增接口 


==1.代理商或商家的申请请求==  
请求：

HTTP HEADER   

'AUTH-TOKEN: {token}'

POST  /users/:id/apply

{
    "user_name":    //*申请人姓名
    "mobile_phone": //*申请人联系方式
    "application_note": // 申请说明
}

//以上有*的是必须提交的信息

回执：

HTTP_202_ACCEPTED  

{ 
   "status":  {
        "code":        // 如果成功，返回 0，否则返回 -1 
        "message":     // "提交失败" 或者
                       // "提交成功！" 或者 其他信息
    },
    "data": {}
}
