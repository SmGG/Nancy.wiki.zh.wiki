# 探索Nancy模块的奥秘

Modules are the lynchpin of any given Nancy application. Modules are the one thing you simply cannot avoid because they are where you define the behavior of your application. In fact declaring a single module is the bare minimum requirement for any Nancy application.

模块是当前任何Nancy应用的关键. 建立模块是无法避免因为在模块中你才能定义你应用的行为. 事实上,声明模块是任何Nancy应用的最低要求.  

A module is created by inheriting from the NancyModule class; it’s as simple as that. Once you have a module you can start defining the behaviors of your application, in the form of routes and the actions they should perform if they are invoked. In short, a module tells Nancy how to behave at runtime.

创建模块时需要从NancyModule派生; 就这么简单. 一旦你有了一个模块, 你就可以开始定义你应用的行为和所要作的操作, 当用户输入匹配到相应的路由的时候动作就会被执行. 简而言之, 模块会告诉Nancy在运行的时候做什么事.  

A module does more than allow you to define application behavior. A module also gives you access to a whole range of useful things such as full information about the current request, access to the context in which the request is being processed, helpers for building up specific kinds of responses (e.g json, xml, files, redirects and so on), rendering views and much more.

一个模块不止能让你定义应用的行为. 在模块内部, 你可以获取到很多有用发的信息, 比如当前请求的所有信息, 当前正在执行请求的上下文, 为了建立特定类型响应所需要的一些辅助方法(例如 json, xml, files (文件), redirects (重定向操作)等 ), 渲染视图等等.

You can have as many modules as you like in your application, just as long as there is at least one and that it has at least one route defined.

在你的应用中, 你想建多少模块就建多少模块, 只要你确保你的每一个都至少定义了一个路由与之相匹配.

## Modules are globally discovered 模块是被暴露在全局的环境下的

Modules can be declared anywhere you like, just as long as they are available in the application domain at runtime. Nancy will scan and identify all types that are descendants of the NancyModule type.  

模块可以在你想要的任何地方定义, 只要你能确保在运行时这些应用在同一个作用域下有效就行. Nancy会扫描并识别出所有的NancyModel类型的后代作为模块.

This means that you could, for example, define modules in external assemblies. As long as the assembly exists in the application domain at runtime - either through a reference or dynamically loaded - it will be scanned. You could leverage this to reuse behavior across applications, you could even create a nice little nuget for it.

这意味着你可以这样做, 例如, 在程序集的外部定义模块. 只要这个程序集在运行时存在于这个应用的作用域下 - 不管是通过引用还是动态加载 - 都会被检测到. 你可以利用这个特性来跨应用重用模块, 甚至是为此创建一个小的nuget包.  

If you think that the scanning sounds expensive, don’t worry. This does not happen on each request to the application, it is part of the startup of any Nancy application and is only performed once and the information is then cached. 

如果说你认为扫描太耗性能, 代价昂贵的话, 别担心, 这不会在每次请求应用的时候都去扫描, 这个是Nancy应用启动时的一部分, 并且只会被执行一次之后这些信息就会被缓存下来, 供下次使用.

## Using modules to create a root for your routes 使用模块为你的路由创建根路由

One of the small, yet neat, features of a module is the ability to define a module path. You can think of this as a root namespace for all the routes that are defined in the module. Each route will be subordinate to the path of the module. This saves you from having to repeat the common parts of the route patterns and also to nicely group your routes together based on their relationship

模块中有一个小的但是很灵巧的功能就是能够定义模块级的路径. 你可以把这个当作是模块中所有路由的根级命名空间. 每个模块中的路由都会是这个模块级路径的下级. 这省去了你重复书写相同部分路由参数的力气, 同时也按照模块间的关系对你的路由进行分组.  

```Csharp
public class ResourceModule : NancyModule
{
    public ResourceModule() : base("/products")
    {
        // would capture routes to /products/list sent as a synchronous GET request
        Get["/list"] = parameters => { 
            return "The list of products"; 
        };
    }
}
```

---

<p align="center">[[« Part 1. Introduction|Introduction]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 3. Defining routes »|Defining routes]]</p>