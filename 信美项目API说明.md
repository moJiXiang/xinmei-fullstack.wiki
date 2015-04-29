#### 公用部分
   1. 当前版本， `var apiBaseUri = 'v1/api'`
   2. 错误返回

      ```
      {
        meta: {
         code: '404',
         message: 'Not Found!'
        }
      }
      ```

   3. 成功返回

      ```
      {
        meta: {
          code: '200',
          message: 'Success Found!'
        },
        // data可能是对象或者数组
        data: []/{}
      }
      ```

#### 接口部分
##### 1.搜索接口

页面需要 | method | url | query
---|---|--- | ---
搜索框 | GET| /search | ?enterprise=天津海量

返回结果：
```
{
    "meta": {
        "code": 200,
        "message": "Find success."
    },
    "data": [
        {
            "lcid": "1201140004920131118124X120000",
            "fei_entname": "天津市海量水产养殖专业合作社",
            "status": 0
        },
        {
            "lcid": "12011300422006091300015120000",
            "fei_entname": "天津海量钢材销售有限公司",
            "status": 0
        }
    ]
}
```