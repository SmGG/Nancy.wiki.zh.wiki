# 视图引擎

The concept of a view engine is quite simple - it takes a “template” and an optional “model” (the data) and outputs (usually) HTML to be rendered into the browser. By default, Nancy ships with a built in view engine known as the [`SuperSimpleViewEngine`](https://github.com/grumpydev/SuperSimpleViewEngine), which supports all the necessities such as layouts, partials, models, conditions and iterations. You can use this without any additional dependencies and it serves up `.html` and `.sshtml` files.  
视图引擎的概念很简单 - 它由 "模板" 和一个可选的 "模型"(数据) 和输出(通常是)需要浏览器渲染的 HTML. 默认情况下, Nancy搭载了一个内置的视图引擎[`SuperSimpleViewEngine`](https://github.com/grumpydev/SuperSimpleViewEngine), 支持所有必须的功能, 例如, 模板, 分布页, 模型, 条件判断和迭代循环. 你可以不需要添加任何依赖, 支持 `.html` 和 `.sshtml` 文件.

The following is an example of what a `.sshtml` file can look like  
下面是一个 `.sshtml` 的例子, 长这样

```html
@Master['MasterPage']

@Section['Content']
    <p>This content from the index page<p>
    <h3>Partials</h3>
    <p>Login box below rendered via a partial view with no model.</p>
    <div id="login">
        @Partial['login'];
    </div>
    <p>Box below is rendered via a partial with a sub-model passed in.</p>
    <p>The submodel is a list which the partial iterates over with Each</p>
    <div id="users">
        @Partial['user', Model.Users];
    </div>
    <h3>Encoding</h3>
    <p>Model output can also be encoded:</p>
    <p>@!Model.NaughtyStuff</p>
@EndSection
```

In addition to the built in engine, Nancy also supports Razor, Spark, NDjango and the dotLiquid view engines as separate packages. By adding a reference to them from your project Nancy will automatically be able to render views using their supported file extensions.  
除了内置的引擎, Nancy还支持 Razor, Spark, NDjango 和 dotLiquid ?????(译者注: 不太清楚他说的是啥意思). 通过在项目中添加对他们的引用, Nancy就会自动能支持渲染他们所支持的文件后缀名.

## Rendering a view from a route action 从路由的Action中渲染视图

To render a view you simply use the View indexer of the `NancyModule` with the appropriate parameters, which might sound complicated, but it really isn’t... honest! :-). There are three overloads which allow you to pass a view name, a model, or both and Nancy will take care of the rest for you, locating the view using a series of “conventions”, which we will discuss later:  
想要渲染视图, 你只需要使用 `NancyModule` 中的视图索引器, 传入合适的参数, 这也许听起来很复杂, 但是其实不然... 真的! :-). 视图索引器有三个重载, 允许你传一个视图名, 或者一个模型, 或者两个都传, Nancy将会自动帮你办妥剩下的事, 使用一系列的 "转换" 找到视图的位置, 这个我们稍后会进行讨论:  

```Csharp
Get["/products"] = parameters => {
    return View["products.html", someModel];
};
```

The view name offers you quite a bit of flexibility in terms of what information it can contain:  
在视图名称上, 有一定的灵活性, 如果你提供的信息足够的话:  

1. Name of the view file with the file extension present (e.g. “products.html”)
2. Name of the view file without the file extension present (e.g. “products”). If there are two, or more, views with the same name, but with different extensions, you will receive an `AmbiguousViewsException` with details on which conflicting views were located.
3. A path, relative to the application root, where Nancy will look for the views (e.g. `products/products.html`). 

---

1. 带有文件名和文件后缀的视图文件名字(例如: "products.html")
2. 没有文件名后缀的视图文件名字(例如:"products"). 如果有两个, 或者多个, 有相同文件名, 但是不同后缀的视图文件, 你会收到一个 `AmbiguousViewsException` 并且会附带具体冲突的视图文件的位置.  
3. 一个路径, 相对于应用的根路径, Nancy会去对应的路径下寻找视图(例如: `products/products.html`).

To learn more on where Nancy looks for views, and how to customize the logic, check out [[View location conventions]]  
如果想要了解更多关于Nancy视图相关的内容, 或者是自定义寻找视图的逻辑, 可以参照 [[View location conventions]]

## Resolving the name of the view from the model 从模型中解析视图名称

If you only pass in a model to the View indexer Nancy will attempt to infer the name and location of the view using another of the default conventions.  
如果你直接给视图索引器传一个模型, Nancy会尝试从模型中推断视图的名字, 并且使用另外的一个默认转换来定位视图的位置.

The convention strips “Model” off the end of the model type if it exists (e.g. ProductsModel becomes products), and then uses that name to attempt to locate the view.  
模型的尾部如果存在 "Model" 的话, 转换将会将其从模型类型名的尾部过滤掉(例如: ProductsModel 会变成 products), 然后尝试使用这个名字来定位视图名称.

In the following route, Nancy will try to locate a view called Products with a file extension that matches any of the installed view engines:  
下面的路由, Nancy 将视图定位一个名为 Products 的, 后缀为已安装的视图引擎所支持的视图文件.

```Csharp
Get["/products"] = parameters => {
    return View[new ProductsModel()];
};
```

As part of the new [[Content Negotiation]] features in 0.12, if Nancy could not find your view, the server will return 406 Not Acceptable instead.  
作为 0.12 版本中新 [[Content Negotiation]] (内容协商) 功能的一部分, 如果Nancy找不到你想要的视图, 服务器会返回一个 406 状态码, 无法接受的参数.

---

<p align="center">[[« Part 9. Bootstrapper|Bootstrapper]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 10. Super Simple View Engine »|The Super Simple View Engine]]</p>