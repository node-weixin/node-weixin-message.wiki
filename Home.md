欢迎使用node-weixin-message

## 安装

```sh
$ npm install --save node-weixin-message
```

## 使用

```js
var nodeWeixinMessage = require('node-weixin-message');
```
## 消息处理


### 公共号消息

[用户消息处理接口](https://github.com/node-weixin/node-weixin-message/wiki/%E5%A4%84%E7%90%86%E7%94%A8%E6%88%B7%E5%8F%91%E9%80%81%E8%BF%87%E6%9D%A5%E7%9A%84%E6%B6%88%E6%81%AF)

[公共号事件处理接口](https://github.com/node-weixin/node-weixin-message/wiki/%E5%A4%84%E7%90%86%E4%BA%A7%E7%94%9F%E7%9A%84%E4%BA%8B%E4%BB%B6%E6%B6%88%E6%81%AF)

[回复用户消息](https://github.com/node-weixin/node-weixin-message/wiki/%E5%9B%9E%E5%A4%8D%E7%94%A8%E6%88%B7%E6%B6%88%E6%81%AF)

[发送模板消息](https://github.com/node-weixin/node-weixin-message/wiki/%E6%8E%A8%E9%80%81%E6%A8%A1%E6%9D%BF%E6%B6%88%E6%81%AF)

### 客户API

[客服API消息回复](https://github.com/node-weixin/node-weixin-message/wiki/%E5%AE%A2%E6%88%B7API%E6%B6%88%E6%81%AF%E5%9B%9E%E5%A4%8D)


### 客服接待列表信息

```js
service.account.list(app, function (error, data) {
  //data
});

```


### 客服在线接待信息

```js
service.account.online(app, function (error, data) {
  //data.kf_online_list
});

```


### 模板消息管理

```js
service.manage.industry(app, 1, 2, function (error, data ) {
  //data.errcode
  //data.errmsg
});

service.manage.template(app, 'TM00015', function (error, data ) {
  //data.errcode
  //data.errmsg
});


```