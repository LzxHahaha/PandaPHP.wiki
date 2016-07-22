## 基础用法

路由中可以定义任意个中间件，每个中间件接受一个`Request`类型和一个`Response`类型的参数。在中间件中使用`Request`的`end`函数可以终止此次请求。

```
Router::get('/hello/:word',
    function ($req, $res) {
        if (!is_null($req->params('word'))) {
            $req->end();
        }
    },
    function ($req, $res) {
        $res->send('hello' . $req->params('word'));
    }
);
```

## 传递参数

中间件中若是想传递值，需要将`Request`设为引用类型，并将值修改放入`Request`的`middlewareData`字段中。

```
Router::get('/hello/:name',
    function ($req, $res) {
        $name = $req->params('name');
        $req->middlewareData['isAdmin'] = $name === '小明';
    },
    function ($req, $res) {
        $isAdmin = $req->middlewareData['isAdmin'];
        if (!$isAdmin) {
            $req->end();
        }
    },
    function ($req, $res) {
        $res->send('hello' . $req->params('word'));
    }
);
```