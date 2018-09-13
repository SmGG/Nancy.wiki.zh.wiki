# 定义路由

*Note: This applies to Nancy 0.17.0 onwards, if you're still using a previous version of Nancy please refer to [[Legacy Routing]]*

*注意: 这篇介绍适用于Nancy 0.17.0 之后的版本, 如果你仍然在使用一个早先的版本请参考 旧版路由介绍 [[Legacy Routing]]*

Routes are defined in the constructor of a module. In order to define a route in Nancy, you need to specify a `Method` + `Pattern` + `Action` + (optional) `Condition`.

路由是在模块的构造函数中定义的. 为了能够在Nancy中定义路由, 你需要明确的指定以下参数  `请求方式` + `路由匹配模式` + `动作` + (可选参数) `执行条件`.

i.e
```Csharp
public class ProductsModule : NancyModule
{
    public ProductsModule()
    {
        Get["/products/{id}"] = _ =>
        {
            //do something
        };
    }
}
```

或者是异步的

```c#
public class ProductsModule : NancyModule
{
    public ProductsModule()
    {
        Get["/products/{id}", runAsync: true] = async (_, token) =>
        {
            //do something long and tedious
            //做一些又臭又长的事
        };
    }
}
```

## Method 请求方式

The Method is the [HTTP method](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) that is used to access the resource. Nancy supports the following methods `DELETE`, `GET`, `HEAD`, `OPTIONS`, `POST`, `PUT` and `PATCH`.

请求方式是指的[HTTP 请求方式](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) 使用来获取资源的方式. Nancy 支持以下方式 `DELETE`, `GET`, `HEAD`, `OPTIONS`, `POST`, `PUT` and `PATCH`.

By default, `HEAD` requests are automatically handled for all routes that are declared for `GET` requests. If you want to manually handle `HEAD` requests, you can set `StaticConfiguration.EnableHeadRouting` to `true` and define the routes in your modules. You can also check to see if `Request.Method` is `"HEAD"` (within your `GET`-routed request) if you need to handle that verb differently, but still want to take advantage of Nancy's automatic `HEAD` routes.

默认情况下, `HEAD` 请求会自动被所有声明为 `GET` 方式的路由所处理. 如果你想要手动处理 `HEAD` 请求, 你可以设置 `StaticConfiguration.EnableHeadRouting` 为 `true` 并且在你的模块中定义相应的路由来处理. 如果你想单独处理某个HEAD请求, 但是又不想失去Nancy自动处理 `HEAD` 路由的特性的话, 你也可以在 `GET`-路由请求的内部手动判断 `Request.Method` 是不是 `"HEAD"` 请求.

## Pattern 匹配模式

A route also needs a Pattern which declares the application-relative URL that the route answers to. The syntax of the Pattern is customizable but the default implementation that ships with Nancy supports capturing combinations of the following:

路由需要定义一个模式来声明与应用的哪个URL相对应, 从而做出应答. 这个匹配模式是可以自定义的, 但是默认情况下Nancy所搭载的路由匹配模式能够捕捉到一下这些组合:

**Note:** Each pattern has a _score_, shown in parentheses - see "Pattern Scoring" below for what these mean.

**注意:** 每个匹配模式都有一个 _分值_, 在括号里 - 具体含义参考下面的 "匹配模式得分"  

1. **Literal segments** - (10,000) - `/some/literal/segments` which require an exact match.
2. **Capture segments** - (1,000) - `/{name}` which captures whatever is passed into the given segment of the requested URL and then passes it into the Action of the route.  
3. **Capture segments *(optional)*** - (1,000) - `/{name?}` by adding the question mark at the end of the segment name the segment can be made optional.
4. **Capture Segments *(optional/default)*** - (1,000) - `/{name?unnamed}/` by adding a value after the question mark we can turn an optional segment into a segment with a default value, should the pattern be the most suited but the segment missing, the value returned will be what comes after the question mark.
5. **RegEx Segment** - (1,000) - `/(?<age>[\d]{1,2})` using [Named Capture Grouped](http://www.regular-expressions.info/named.html) Regular Expressions, you can get a little more control out of the segment pattern. If you don't need to capture anything then you can use a non-capturing group like `(?:regex-goes-here)`
6. **Greedy Segment** - (0) - `/{name*}` by adding a star/asterisk to the end of the segment name, the pattern will match any value from the current forward slash onward.  
7. **Greedy RegEx Segment** - (100) - `^(?<name>[a-z]{3,10}(?:/{1})(?<action>[a-z]{5,10}))$` a segment composed of a RegEx and Greedy segment, this captures the entire path after the forward slash, The segment must start with `^(` and end with `)$` so we know the start/finish of the greedy regular expression segment.
8. **Multiple Captures Segment** - (100) - `/{file}.{extension}` or `/{file}.ext` a segment containing a mix of captures and literals.

---

1. **无参数文字分割** - (10,000) - `/some/literal/segments` 要求完全匹配,一模一样.  
2. **带有可捕获片段的** - (1,000) - `/{name}` 通过请求的URL地址, 能够捕获到对应片段的值, 不管是什么值, 并传递给对应路由的Action中进行处理.  
3. **带有可捕获片段的 *(可选的)*** - (1,000) - `/{name?}` 通过在片段的末尾添加一个问号可以让这个路由片段作为可选项.
4. **带有可捕获片段 *(可选的/有默认值的)*** - (1,000) - `/{name?unnamed}/` 通过在问号后边添加一个值, 你可以将可选片段转换为有默认值的片段, 当这个路由匹配模式是最符合的, 但是却没有这个片段的时候, 传递给Action的参数将是问号后给定的默认值.  
5. **正则表达式片段** - (1,000) - `/(?<age>[\d]{1,2})` 使用 [命名捕获组](http://www.regular-expressions.info/named.html) 正则表达式, 你可以更强有力的控制你的片段. 如果你不想要捕获任何东西, 你可以使用非捕获组像这种 `(?:regex-goes-here)`
6. **贪婪捕获片段** - (0) - `/{name*}` 通过在片段的末尾添加一个星号, 这个模式将会匹配当前/之后的所有内容.  
7. **贪婪正则捕获片段** - (100) - `^(?<name>[a-z]{3,10}(?:/{1})(?<action>[a-z]{5,10}))$` 一个由正则和贪婪片段组成的片段, 这个可以捕获到当前/之后的所有路径, 这个片段必须 `^(` 开头, 并以 `)$` 结尾, 这样我们才能知道贪婪正则表达式片段的开头和结尾.
8. **多个捕获片段** - (100) - `/{file}.{extension}` 或者 `/{file}.ext` 这种就是一个片段中混合着多个捕获片段和文本.

Pattern segments can be combined, in any order, to create a complex Pattern for a route. It’s worth noting that capture segments are greedy, meaning they will match anything in the requested URL until another segment matches or until the end of the URL is reached.

以上的捕获片段是可以以任意顺序结合起来使用的, 这样可以为一个路由创造出复杂的匹配模式. 值得注意的是片段的捕获是贪婪的, 他们直到碰到另一个更符合的片段或者是URL的结尾才会停下来.  

## Pattern Scoring 匹配模式得分(路由匹配的优先级规则)

Sometimes you may end up with two routes which end up giving a positive match.

有时候你会碰到两个路由都能匹配上的时候

For example say we defined the following:
比如下边的例子:

```Csharp
public class HomeModule : NancyModule
    {
        public HomeModule()
        {
            Get["/{category}"] = parameters => "My category is " + parameters.category;

            Get["/sayhello"] = _ => "Hello from Nancy";

        }
    }
```

The first route contains a Captured Segment, while the second route is a Literal Segment.

第一个路由包含一个捕获片段, 而第二个路由是一个纯文本片段

When the routes are matched they get scored. 

当路由符合相应的匹配模式时, 他们会获得一个得分.

A literal has a score of `10000` while a capture has a score of `1000`, if both routes contain the same number of segments then the route with the highest score wins and that route is picked.

一个文本的片段被匹配到会获得 `10000` 分, 然而一个捕获片段被匹配到时会获得 `1000` 分, 如果两个路由拥有相同数量的片段, 那么Nancy会选择得分高的路由作为获胜者, 并执行相应的动作.

If we browse to the URL `http://www.site.com/sayhello` both routes would match and the 2nd route would score `10000` and that method will execute.

如果我们浏览 `http://www.site.com/sayhello` 这个URL, 两个路由都应该可以被匹配到, 但是第二个路由的得分是 `10000` 分, 获胜, 那么这个路由下的方法就会被执行.

## Action 动作

A route Action is the behavior which is invoked when a request is matched to a route. It is represented by a lambda expression of type `Func<dynamic, dynamic>` where the dynamic input is a `DynamicDictionary`, a special dynamic type that is defined in Nancy and is covered in [[Taking a look at the DynamicDictionary]]

一个路由动作是指当请求和一个路由相匹配时应用所作出的动作或者是行为. 他是一个 `Func<dynamic, dynamic>` 类型的lambda表达式, 其中dynamic输入是一个 `DynamicDictionary` 类型的字段, Nancy中定义的特殊 dynamic(动态类型) 会在 [[Taking a look at the DynamicDictionary]] 中讲述.

The response can be any model and the final result will be determined by [[Content Negotiation]]. However, if it is of the type `Response` then content negotiation will be ignored and the response will be sent straight back to the host.

响应可以是任何的模型, 最终的结果由 [[Content Negotiation]] (内容协商) 决定. 但是, 如果是 `Response` 响应, 那么内容协商会被忽略, 响应会被直接返回给主机.

The `Response` object declares several implicit cast operators which enables an action to also return, instead of a `Response` object, any of the following

Nancy 声明了几个隐式转换, 可以将这些转换为 `Response` 对象, 这样action就可以不用组装 `Response` 对象, 可以直接返回这些值, 具体如下  

1. `int` which will be interpreted as a HTTP status code of the response
2. `HttpStatusCode` enumerable value
3. `string` which will be interpreted as the body of the response
4. `Action<Stream>` which is a function that writes to the response stream

---

1. `int` 整数类型 会被转换为HTTP状态码返回  
2. `HttpStatusCode` 枚举类型
3. `string` 字符串类型会被放置在响应的主体中  
4. `Action<Stream>` 是一个向相应中写入文件流的函数

## Condition 条件

The last part is an optional Condition that can be used to make sure that a route is only matched if certain conditions are met. This could e.g be a check to ensure that the route is only invoked if it was used by a mobile user-agent. A route condition is defined using a lambda expression of type `Func<NancyContext, bool>`.

最后一部分是一个可选条件, 被用来保证一个路由只有在特定的条件下才会被匹配到. 比如这个东西可以用来保证只有用户在用手机访问的时候才会被访问到. 路由条件定义的时候是一个类型为 `Func<NancyContext, bool>` 的lambda表达式.

```Csharp
Post["/login", (ctx) => ctx.Request.Form.remember] = _ =>  
{
     return "Handling code when remember is true!";
};

Post["/login", (ctx) => !ctx.Request.Form.remember] = _ =>  
{
     return "Handling code when remember is false!";
};
```

## Route Segment Constraints 路由片段约束

*Note: Route segment constraints was introduced in version 0.21*  
*注意: 路由片段约束是在 0.21 版本之后引入的*

Route segment constraints allows you apply certain constraints to your captured route segments. To apply a constraint to a segment, simply add a `:` followed by the name of the constraint to the route segment:

路由片段约束能够让你将特定的约束应用到你要捕捉的片段. 使用片段约束, 你只需要在要捕获的路由片段后加一个 `:` 后边跟着约束的名称即可.

```Csharp
Get["/intConstraint/{value:int}"] = parameters => "Value " + parameters.value + " is an integer.";
```

This will result in your route only getting hit if the value of the `value` segment is an integer.

这样你的路由在 `value` 片段的值是一个整数的时候才会被匹配到
  
The following constraints are available out of the box:
下面是Nancy框架中自带的约束规则:

 - `int` - Allows only `Int32` (`int`) values.
 - `long` - Allows only `Int64` (`long`) values.
 - `decimal` - Allows only decimal values.
 - `guid` - Allows only GUID values.
 - `bool` - Allows only boolean values.
 - `alpha` - Allows only values containing alphabetical character.
 - `datetime` - Allows only date values, optionally containing time.
 - `datetime(format)` (**Added in 0.22**) - Allows only date and/or time values with the specified `format`. For format values, see [Custom Date and Time Format Strings](http://msdn.microsoft.com/en-us/library/8kb3ddd4.aspx)
 - `min(minimum)` - Allows only integer values with the specified `minimum` value.
 - `max(maximum)` - Allows only integer values with the specified `maximum` value.
 - `range(minimum, maximum)` - Allows only integer values within the specified range. (Between `minimum` and `maximum`)
 - `minlength(length)` - Allows only values longer than the specified minimum `length`.
 - `maxlength(length)` - Allows only values shorter that the maximum `length`.
 - `length(minimum, maximum)` - Allows only values with length within the specified range. (Between `minimum` and `maximum`)
 - `version` (**Added in 1.2**) - Allows only [`Version`](https://msdn.microsoft.com/en-us/library/system.version%28v=vs.110%29.aspx) values, e.g. `1.2.0`.

--

 - `int` - 只允许 `Int32` (`int`).
 - `long` - 只允许 `Int64` (`long`).
 - `decimal` - 只允许 decimal.
 - `guid` - 只允许 GUID.
 - `bool` - 只允许布尔值.
 - `alpha` - 只允许纯字母的值.
 - `datetime` - 只允许日期值, 可以带着时间.
 - `datetime(format)` (**0.22 版本添加的新特性**) - 只允许特定格式的日期时间值. 日期是时间格式可以参考 [Custom Date and Time Format Strings(自定义日期时间格式字符串)](http://msdn.microsoft.com/en-us/library/8kb3ddd4.aspx)
 - `min(minimum)` - 只允许比指定最小值 `minimum` 大的整数.
 - `max(maximum)` - 只允许比指定最大值 `maximum` 小的整数.
 - `range(minimum, maximum)` - 只允许在指定区间内的整数 (在最小值 `minimum` 和 最大值 `maximum` 之间)
 - `minlength(length)` - 只允许最小长度比 `length` 长的值.
 - `maxlength(length)` - 只允许最大长度比 `length` 短的值.
 - `length(minimum, maximum)` - 只允许长度介于指定区间之内的值. (在最小值 `minimum` 和 `maximum` 之间)
 - `version` (**1.2版本添加的新特性**) - 只允许版本号 [`Version`](https://msdn.microsoft.com/en-us/library/system.version%28v=vs.110%29.aspx) , e.g. `1.2.0`.

### Custom Constraints 自定义约束

You can also implement your own, custom constraints. It's as easy as implementing `IRouteSegmentConstraint` and it will automatically be picked up by Nancy, SDHP-style. You can also derive your constraint from one of these convenience classes:

你也可以实现你自己的, 自定义约束. 很简单, 只需要实现接口 `IRouteSegmentConstraint` 即可, 然后就会被Nancy自动识别, SDHP-风格. 你可以从以下工具类之一中派生你的约束

 - `RouteSegmentConstraintBase<T>` - Base class for a named constraint.
 - `ParameterizedRouteSegmentConstraintBase<T>` - Base class for a named constraint that accepts arguments.
 
 ---

 - `RouteSegmentConstraintBase<T>` - 命名约束基类.
 - `ParameterizedRouteSegmentConstraintBase<T>` - 可以接收参数的命名约束基类.

#### Example 例子

Here's an example implementation of an e-mail constraint (_although very simplified_):
这是一个实现e-mail约束的例子 (_虽然十分简单_):

```Csharp
public class EmailRouteSegmentConstraint : RouteSegmentConstraintBase<string>
{
    public override string Name
    {
        get { return "email"; }
    }

    protected override bool TryMatch(string constraint, string segment, out string matchedValue)
    {
        if (segment.Contains("@"))
        {
            matchedValue = segment;
            return true;
        }

        matchedValue = null;
        return false;
    }
}
```

And usage:

```Csharp
Get["/profile/{value:email}"] = parameters => "Value " + parameters.value + " is an e-mail address.";
```

This route will only get hit as long as the `value` segment contains a `@`. The value that's passed to the route is the value returned through the `matchedValue` out parameter.

这个路由片段只会在 `value` 片段的值包含 `@` 时才会被匹配. 通过参数 `matchedValue` URL中的值被传递给route参数, 经过处理后最终返回出来.

#### Resources 资源

Head over to the [Constraints Sample Project](https://github.com/NancyFx/Nancy/tree/master/samples/Nancy.Demo.ConstraintRouting) to look at some samples or take a look at the [existing constraint implementations](https://github.com/NancyFx/Nancy/tree/master/src/Nancy/Routing/Constraints).
前往 [约束示例项目](https://github.com/NancyFx/Nancy/tree/master/samples/Nancy.Demo.ConstraintRouting) 看看例子, 或者看看[Nancy源码中现有的约束实现](https://github.com/NancyFx/Nancy/tree/master/src/Nancy/Routing/Constraints).

## The secret for selecting the right route to invoke 正确匹配路由的秘密

There are a couple of gotchas you should be aware of when it comes to the default behavior, in Nancy, for selecting which route to invoke for a request. It sounds easy enough, you pick the one that matches the `Method`, `Pattern` and `Condition` of the request, right? In the simplest case that is true and how it is selected, but what if things are a bit more complicated?

在Nancy中, 使用默认方式来进行路由匹配的时候, 有这么几个陷阱你应当注意一下. 当你根据 `Method`, `Pattern` 和 `Condition` 来选择所匹配的路由的时候, 看起来好像很简单, 对吧? 在简单的情况下好像是对的, 但是要是事情比较复杂怎么办呢?  

You could, for example, have two routes with patterns that would capture the same request under certain circumstances. These two routes could either be defined in the same module or split across several modules.  

例如, 你会碰到这种情况, 在特定情况下, 同一个请求会有两个路由与之匹配. 这两个路由要么是被定义在同一个模块中, 要么是在不同的模块中.

Turns out it’s not complicated after all, you just need to remember a couple of things

其实, 并没有那么复杂(胡咋), 你只需要记住以下几点

1. The order in which modules are loaded are non-deterministic in between application start-ups
2. Routes in a given module are discovered in the order in which they are defined
3. If there are several possible matches, the most specific match, i.e the route pattern that has the highest number of matching literal segments and fewest capture segments
4. If two, or more, routes are equal matches to a request, the first one is selected and which one this is depends on the module load order and the route order inside of the modules

---

1. 当应用启动时, 模块的加载数序是不确定的
2. 路由在给定模块中的加载顺序是由他们的定义顺序决定的
3. 如果有多种可能的匹配结果, 最具体的详细的会被匹配到. 例如, 拥有最多数量的纯文本片段的和少数量的捕获片段的路由
4. 如果两个或者多个路由相对于同一个请求来说匹配度是相同的话, 第一个会被匹配到, 但是至于哪个算是第一个, 就要看模块的加载顺序和路由在模块中的定义顺序了

## Going crazy with routes 我为路由狂

Below are some samples of what routes in Nancy can look like. They cover some of the possible usages, but not all of them.  

下面是一些路由的例子, 他们在Nancy中大概长这样. 覆盖到了一些可能的用法, 但绝不是全部用法.

```Csharp
// would capture routes like /hello/nancy sent as a GET request
Get["/hello/{name}"] = parameters => {
    return "Hello " + parameters.name;
};

// would capture routes like /favoriteNumber/1234, but not /favoriteNumber/asdf as a GET request
Get["/favoriteNumber/{value:int}"] = parameters => {
    return "So your favorite number is " + parameters.value + "?";
};

// would capture routes like /products/1034 sent as a DELETE request
Delete[@"/products/(?<id>[\d]{1,7})"] = parameters => {
    return 200;
};

// would capture routes like /users/192/add/moderator sent as a POST request
Post["/users/{id}/add/{category}"] = parameters => {
    return HttpStatusCode.OK;
};
```

## Separating interface from implementation 接口与实现的分离

In practice it is often good design to separate a service interface from the implementation.

在实际情况中将接口和实现分离是一个比较好的设计

```Csharp
Get["/favoriteNumber/{value:int}"] = FavoriteNumber;
```

We can separate the implementation by writing a method `FavoriteNumber`:
我们可以通过写 `FavoriteNumber` 方法来实现接口

```Csharp
private dynamic FavoriteNumber (dynamic parameters) {
    return "So your favorite number is " + parameters.value + "?";
}
```

---

<p align="center">[[« Part 2. Exploring the Nancy module|Exploring the Nancy module]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 3. Custom routing »|Custom Routing]]</p>