#### 公用变量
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

#### 1.