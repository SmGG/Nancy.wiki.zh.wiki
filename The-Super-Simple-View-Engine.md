# 炒鸡煎蛋的视图引擎

The Super Simple View Engine, also known as SSVE, is a regex (the implementation uses regular expressions to perform substitutions) based view engine that was designed to support simple templating scenarios, so a lot of the features you see in other engines may not be available.  
The Super Simple View Engine, 也可以叫做 SSVE, 是一个基于正则(实现方式是使用正则表达式进行替换)的视图引擎, 被设计用来支持模板比较简单的情况, 所以有许多你在其他引擎中无法使用的功能.  

There is no need to install a separate Nuget to use the engine as it is embedded into the main Nancy assembly, and will automatically be wired up and ready to use in your application. The engine handles views with either `sshtml`, `html` or `htm` file extensions.  
因为被嵌入了 Nancy 的主程序集中, 所以不需要安装 Nuget 包就能使用, 而且不需要配置就可以在你的硬哟个中使用. 引擎支持 `sshtml`, `html`, `htm` 文件后缀.

Models can either be standard types, or `ExpandoObjects` (or, in reality, any other object implementing `IDynamicMetaObjectProvider` that implements `IDictionary<string, object>` to access its properties).  
模型可以是标准的类型, 也可以是 `ExpandoObjects` (或者是, 事实上, 任何实现 `IDynamicMetaObjectProvider` 实现于 `IDictionary<string, object>` 的对象, 能够获取到内部属性的对象).

All commands have an optional semi-colon delimiter which can be used to remove ambiguity. Any `[.Parameters]` parameter can be multiple levels deep (e.g. `This.Property.That.Property`).  
所有的命令都有一个可选的分号分隔符来去除歧义. 任何 `[.Parameters]` 参数都可以有多级的深度 (例如 `This.Property.That.Property`).

As SSVE is a regular expression based view engine there is no “code execution”, so you cannot specify an arbitrary chunk of your own code to execute. The built in syntax/commands that you can use are as follows.  
因为 SSVE 是一个基于正则表达式的视图引擎, 所以里边没有 "代码运行", 你可以生命任意的一块代码去执行. 内置可用的语法和命令如下.

Please note that all quotes should be _single-quotes_ in the expressions  
请注意, 所有表达式中的引号都应该是 _单引号_

## Standard variable substitution 标准变量替换

Replaces with the string representation of the parameter, or the model itself if a parameter is not specified. If the substitution can not be performed, for instance if you specify an invalid model property, it will be substituted with `[Err!]`
替换字符串所代表的参数, 如果模型本身没有神明此参数, 那么将会是模型本身. 如果替换不能被执行, 比如说你声明了一个无效的模型属性, 他将会被替换为 `[Err!]`

Syntax 语法
```
@Model[.Parameters]
```

Example 例子
```
Hello @Model.Name, your age is @Model.User.Age
```

## Iterators 迭代器 循环语句

Enables you to iterate over models that are collection. Iterators cannot be nested  
能让你对集合类型的模型进行循环遍历. 循环无法进行嵌套

Syntax
```
@Each[.Parameters]
   [@Current[.Parameters]]
@EndEach
```

`@Each` will implicitly be associated with the model and for each iteration the `@Current` will represent the current item in the collection. `@Current` can be used multiple times in the iterator block, and is accessed in the same way as `@Model`.  
`@Each` 会与模型隐士的关联起来, 并且每次循环 `@Current` 将会代表集合中的当前项. `@Current` 可以在循环块中使用多次, 访问方式和 `@Model` 相同.

Example
```
@Each.Users
   Hello @Current.Name!
@EndEach
```

## Conditionals 条件语句

Parameters must be a boolean (see Implicit Conditionals below). Nesting of @If and @IfNot statements is not supported.  
参数必须是一个布尔值(参见下边的隐式条件). 同样也不支持 @If 和 @IfNot 的嵌套.

Syntax: 
```
@If[Not].Parameters
   [contents]
@EndIf
```

Example
```
@IfNot.HasUsers
   No users found!
@EndIf
```

### Implicit Conditionals 隐式条件语句

If the model has property that implements `ICollection` then you can use an implicit conditional. The implicit conditional syntax is the same as a normal conditional, but the `Parameters` part can have a `Has`-prefix. The conditional will be true if the collection contains items, and false if it does not or if it is null.  
如果一个模型属性实现 `ICollection`, 那么你就可以使用隐式条件, 隐式条件和正常的条件是一样的, 但是 `Parameters` 部分可以有一个 `Has` -前缀. 如果集合包含内容, 那么条件就是真, 如果集合中不包含内容或者是为 null, 那么就是假.

Syntax
```
Has[CollectionPropertyName]
```

Example
```
@If.HasUsers
   Users found!
@EndIf
```

The above example will expand to "Users found!" if the model has a collection called `Users` and it contains items; if the collection is empty then the text would not be displayed.  
上述的例子中, 当模型中的集合包含 `Users` 并且其中有内容, 那么这个语句块就会被展开为 "Users Found!"; 如果集合是空的, 那么这句话就不会被展示出来.

## HTML Encoding HTML 编码

Both the `@Model` and `@Current keywords` (with or without parameters) can have an optional `!` operator, after the `@`, to HTML encode the output.
所有的 `@Model` 和 `@Current` 关键字(不管是带不带参数) 都有一个可选的 `!` 操作符, 在 `@` 之后, 可以将输出的内容进行HTML编码.

Syntax
```
@!Model[.Parameter]
@!Current[.Parameter]
```

Example
```
@!Model.Test

@Each
   @!Current.Test
@EndEach
```

## Partials 分布页

Renders a partial view. A property of the current model can be specified to be used as the partial view's model, or it may be omitted to use the current view's model instead. The file extension of the view is optional.  
渲染一个分布页. 当前模型的属性可以被指定为分布页的模型, 或者可以被省略直接使用当前页的模型. 页面的扩展名是可选的.  

Syntax
```
@Partial['<view name>'[, Model.Property]]
```

Example
```
// Renders the partial view with the same model as the parent
@Partial['subview.sshtml'];

// Renders the partial view using the User as the model
@Partial['subview.sshtml', Model.User];
```

## Master pages and sections 母版和区域

You can put shared layout in a master page and declare content sections that will be populated by the views. It is possible to have nested master pages and you are not obligated to provide content for all of the content sections.  
你可以吧共享的布局放到一个母版页中并且声明的内容区域也会被视图所填充. 模板页是可以嵌套的, 并且你也不需要为所有的区域都提供内容. 

The master pages will have access to the `@Model` of the view and the file extension is optional when specifying the name of the master to use in your view.  
模板页也能够访问到视图中的 `@Model`, 声明母版的时候也似乎可以省略后缀的.

You can use the `@Section` tag multiple times and is used to both declare a content section, in a master page, and to define the content blocks of a view.  
你可以多次使用 `@Section` 标签, 既可以在母版页中声明内容区域, 也可以在视图内定义内容区域.  

Syntax
```
@Master['<name>']

@Section['<name>']
@EndSection
```

Example
```
// master.sshtml
<html>
<body>
@Section['Content'];
</body>
</html>

// index.sshtml
@Master['master.sshtml']

@Section['Content']
   This is content on the index page
@EndSection
```

### Anti-forgery token 防伪令牌

Renders an anti-forgery token, on the page, in an hidden input to prevent cross-site request forgery attacks. The token will automatically be validated when a new request is posted to the server (assuming CSRF protection hasn’t been turned off).  
在页面上渲染一个防伪令牌, 在一个隐藏域中, 可以防止跨站伪造攻击. 当请求被发送的服务器时, 令牌会自动被验证(假设 CSRF 保护没有被关闭).

Syntax
```
@AntiForgeryToken
```

Example
```
@AntiForgeryToken
```

### Path expansion 路径展开

Expands a relative paths to a fully qualified URL.  
将相对路径展开为一个合法的URl.

Syntax
```
@Path['<relative-path>']
```

Example
```
@Path['~/relative/url/image.png']
```

Starting from v1.2, SSVE performs automatic path expansion in all HTML attributes (more specifically, in all `name="value"` pairs, both with single and double quotes around `value`) where attribute value starts with `~/`. For example, `<a href="@Path['~/relative/path']" ...>` can be significantly shortened to `<a href="~/relative/path" ...>`.  
从 1.2版本开始, SSVE 对所有的HTML属性提供自动路径展开功能(更具体的来说, 所有的 `name="value"` 对, 不管是单引号还是双引号包裹的 `value`) 只要是属性中以 `~/` 开头. 例如, `<a href="@Path['~/relative/path']" ...>` 会被简化为 `<a href="~/relative/path" ...>`.

### Extending the SSVE 扩展 SSVE

It is possible to extend the SSVE to support additional 'matchers' to meet your needs.  [This stackoverflow post](http://stackoverflow.com/a/23614404/350933) gives an example of how to do this by describing how you could extend the SSVE to support text translation substitutions similar to the "@Text.TranslationKey" token support of the Razor View Engine.  
扩展 SSVE 引擎来支持更多 "匹配器" 以满足你的需求也是可以的. [这篇 stackoverflow 上的贴子](http://stackoverflow.com/a/23614404/350933) 给出了一个例子, 你如何能够扩展 SSVE 来支持文本转换, 和 Razor 视图引擎中的 "@Text.TranslationKey" 相似.

---

<p align="center">[[« Part 10. View Engines|View Engines]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 10. Razor »|Razor View Engine]]</p>