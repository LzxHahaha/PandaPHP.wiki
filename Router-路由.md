## 基础路由

使用方式：
```
Router::get('/router', function ($req, $res) { $req->send('hello world'); });

Router::post('/router', function ($req, $res) { $req->send('hello world'); });
```

目前已实现`GET`、`POST`方法。

### 参数

路由定义中可以定义参数，并使用`Requset`类的`params`字段进行访问：
```
Router::get('/hello/:word', function ($req, $res) { $res->send('params: '.$req->params('word')) });
```

## 分组路由

路由目前可按`前缀`、`中间件`进行分组：
```
Router::group(['prefix' => '/prefix'], function () {
    Router::get('/foo', function ($req, $res) { $res->send('GET /prefix/foo') });
});

Router::group(['middleware' => function ($req, $res) { $res->send('middleware is work<br/>'); }], function () {
    Router::get('/foo', function ($req, $res) { $res->send('/foo') });
});
```
