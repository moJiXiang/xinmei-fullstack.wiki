#### 公用部分
   1. 当前版本， `var apiBaseUri = 'v1/api'`
   2. API url都为`apiBaseUri + '/search'`
   3. 错误返回

      ```
      {
        meta: {
         code: '404',
         message: 'Not Found!'
        }
      }
      ```

   4. 成功返回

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

***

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
##### 2.从企+得到单个企业信息

页面需要 | method | url 
---|---|---
搜索框 | GET| /company/:lcid

返回结果：
```
{
    "meta": {
        "code": 200,
        "message": "Find success."
    },
    "data": {
        "lcid": "1201140004920131118124X120000",
        "fei_entname": "天津市海量水产养殖专业合作社",
        "zzjgdm": null,
        "fei_regno": "120222NA001124X",
        "epp_name": "张海亮",
        "fei_regcap": "400",
        "fei_regcapcurname": "人民币",
    }
}
```

##### 3.从企+上面得到该企业投资的相关公司

页面需要 | method | url 
---|---|---
搜索框 | GET| /company/:lcid/maininvest

```
{
    "meta": {
        "code": 200,
        "message": "Find success."
    },
    "data": [
        {
            "lcid": "A089252440000",
            "entname": "上海腾讯影业文化传播有限公司",
            "regcap": "1000",
            "esdate": "2015-02-05",
            "sub_lcid": "310104000022015020500021310000",
            "s_ext_nodenum": "310000",
            "industryco": "7299"
        },
        {
            "lcid": "A089252440000",
            "entname": "上海腾讯企鹅影业文化传播有限公司",
            "regcap": "1000",
            "esdate": "2015-02-05",
            "sub_lcid": "310104000022015020500013310000",
            "s_ext_nodenum": "310000",
            "industryco": "7299"
        }
    ]
}
```

#### 4.从企+上面得到该企业的股东

页面需要 | method | url 
---|---|---
搜索框 | GET| /company/:lcid/investment

```
{
    "meta": {
        "code": 200,
        "message": "Find success."
    },
    "data": [
        {
            "id": "26688752",
            "lcid": "A089252440000",
            "fei_enname": "深圳市腾讯计算机系统有限公司",
            "fei_regcap": "6500.00",
            "eii_inv": "张志东",
            "eii_subconam_or_acconam": "1485.7115",
            "fei_regcapcurname": "人民币",
            "conprop": "15.639068",
            "fei_entstatus": "1",
            "fei_entstatusname": "在营",
            "condate": "1900-01-01",
            "eii_subconam_or_acconam_1": null,
            "invtype": null,
            "sub_lcid": null
        },
        {
            "id": "26688753",
            "lcid": "A089252440000",
            "fei_enname": "深圳市腾讯计算机系统有限公司",
            "fei_regcap": "6500.00",
            "eii_inv": "许晨晔",
            "eii_subconam_or_acconam": "742.859",
            "fei_regcapcurname": "人民币",
            "conprop": "7.819568",
            "fei_entstatus": "1",
            "fei_entstatusname": "在营",
            "condate": "1900-01-01",
            "eii_subconam_or_acconam_1": null,
            "invtype": null,
            "sub_lcid": null
        }
    ]
}
```

#### 5.根据企业lcid从企家上面下载数据，包括公司的信息，公司的股东信息，公司的关联公司信息

页面需要 | method | url | data
---|---|---|---
搜索框 | POST| /loadqydata | {lcid: 'xxx'}

```
{
    "meta": {
        "code": 200,
        "message": "Load Data success."
    }
}
```

