First of all, welcome to Nancy! Our main inspiration is the Sinatra framework for Ruby and, hence, Nancy was named after the daughter of Frank Sinatra :) Many people wonder what **Fx** in NancyFx means so here it is (drum roll); it just means *framework*! NancyFx is the name of the umbrella project that contains all the components.

首先, 欢迎来到Nancy! 我们主要的灵盖来源于Ruby的Sinatra框架, 因此Nancy名字来源于Frank Sinatra 的女儿的名字:) 很多人都在奇怪 NancyFx 中的 **Fx** 是什么意思, 它的含义就是(击鼓声): Fx 的含义就是 *framework*! NancyFx 是一个大型项目, 包含了所有的子项目  

These guides will give you a quick tour of some of the features in Nancy without diving into too many details. There will be more to things than meets the eye so we invite you to explore Nancy on your own as well!

这个指导手册将会快速的让你了解到对Nancy的一些功能但是并不会介绍过多的细节, 因为事情可能比看上去还要复杂很多, 所以我们也邀请你一起亲自来探索Nancy!  

Nancy is a lightweight, low-ceremony, framework for building HTTP based services on .NET and [Mono](http://mono-project.com). The goal of the framework is to stay out of the way as much as possible and provide a super-duper-happy-path to all interactions.

Nancy 是一个轻量级的, 不拘小节的框架, 可以用来在.NET 和 Mono上构建基础的HTTP服务. 框架的目标是尽可能的排出所有外界干扰, 给所有的交互提供一个super-duper-happy-path.  

This means that everything in Nancy is setup to have sensible defaults and conventions, instead of making you jump through hoops and go through configuration hell just to get up and running. With Nancy you can go from zero to website in a matter of minutes. Literally.

这意味着Nancy中的所有东西都被合理的设置和建立了默认值和约定, 而不是让你在要搭建一个项目的时候就被重重阻碍和配置地狱搞得焦头烂额. 使用Nancy你可以在几乎几分钟之内就可以实现从零到一的跨越, 建立一个网站.  

Nancy is designed to handle `DELETE`, `GET`, `HEAD`, `OPTIONS`, `POST`, `PUT` and `PATCH` requests and provides a simple, elegant, [Domain Specific Language (DSL)](http://en.wikipedia.org/wiki/Domain-specific_language) for returning a response with just a couple of keystrokes, leaving you with more time to focus on the important bits.. **your** code and **your** application.

Nancy 的设计可以简单, 优雅的处理诸如 `DELETE`, `GET`, `HEAD`, `OPTIONS`, `POST`, `PUT` 和 `PATCH` 请求, 是一种可以让你只需要简单输入几行代码就额可以返回一个服务器响应的DLS[Domain Specific Language (DSL特定领域语言)](http://en.wikipedia.org/wiki/Domain-specific_language), 让你可以花更多的时间专注于重要的地方, 比如 **你的** 代码和 **你的** 应用.  

All of this is built, by the community, as an open-source framework, meaning you get full access to the source code, and is licensed under the [MIT license](http://www.opensource.org/licenses/mit-license.php).

所有的这一切都是Nancy社区构建的, 完全开源的, 这意味着你可以完全的接触源代码, 并且是 [MIT license](http://www.opensource.org/licenses/mit-license.php).

You can get Nancy from [Nuget](http://nuget.org), [our TeamCity server](http://teamcity.codebetter.com/project.html?projectId=project112&tab=projectOverview&guest=true) (for latest builds) or download the source from our [GitHub repositories](http://nancyfx.org).

你可以从 [Nuget](http://nuget.org) 上获取Nancy, [我们的 TeamCity server](http://teamcity.codebetter.com/project.html?projectId=project112&tab=projectOverview&guest=true) (最近的生成) 或者是从 [GitHub repositories](http://nancyfx.org) 上下载源代码.

## 一次建立, 处处运行

Nancy is built to run anywhere and we mean it. Right from the start, Nancy was designed to not have any dependencies on existing frameworks. Built with the [.NET framework client profile](http://msdn.microsoft.com/en-us/library/cc656912.aspx), Nancy can be used pretty much wherever you want to, since it’s completely self contained with its own request and response objects.

Nancy 生来就是为了可以在所有地方都能运行的, 这不是开玩笑. 从一开始 Nancy 就被设计成不依赖于任何现存的框架. 使用 [.NET framework client profile](http://msdn.microsoft.com/en-us/library/cc656912.aspx) 构建, Nancy 几乎可以部署在任何你想要部署的地方, 因为它本身就包含了自己所需要的请求和回应对象.  

One of the core concepts in Nancy is hosts. A host acts as an adaptor for a hosting environment and Nancy, thus enabling Nancy to run on existing technologies such as ASP.NET, WCF and [OWIN](http://owin.org), or integrated in any given application.

Nancy 的一个核心概念就是宿主. 宿主作为Nancy和宿主环境之间的适配器, 让Nancy可以在几乎任何现有的环境下运行, 例如 ASP.NET, WCF 和 [OWIN](http://owin.org), 或者是集成到任何已有的应用中.  

Specific host implementations are not shipped with the core Nancy framework. They are shipped separately, as are many other additional functionalities such as forms authentication, from the sources mentioned earlier. Building a Nancy application is like picking your favourite parts from a web framework buffet! Usually the bare minimum you will use when building a Nancy service are the core framework and a host.

具体的宿主实现并没有搭载在Nancy的核心框架上. 他们是被分开的, 像许多其他的附加功能一样, 比如前边提到的表单认证. 建立一个Nancy应用就像在一个网站框架自助餐上选取你最喜爱的食物一样! 通常情况下, 建立一个Nancy服务的最小集包含核心框架和一个宿主.  

## The super-duper-happy-path

The “super-duper-happy-path” (or **SDHP** if you’re ‘down with the kids’ :wink:) is a phrase we coined to describe the ethos of Nancy; and providing the “super-duper-happy-path” experience is something we strive for in all of our APIs.

"super-duper-happy-path" (或者是 **SDHP** 如果你受够了这种孩子气的说法 :wink:) 是我们创造的一个用来形容Nancy气质的短语; 并且提供一种"super-duper-happy-path" 的体验也是我们编写所有API的目标.

While it’s hard to pin down exactly what it is, it’s a very emotive term after all, but the basic ideas behind it are:

然而很难具体的描绘这是什么意思, 毕竟这是一个十分感性的描述, 但是他的基本含义如下:

* “It just works” - you should be able to pick things up and use them without any mucking about. Added a new module? That’s automatically discovered for you. Brought in a new View Engine? All wired up and ready to go without you having to do anything else. Even if you add a new dependency to your module, by default we’ll locate that and inject it for you - no configuration required.

* "拿过来就能跑" - 你能把东西拿过来就用, 不需要做任何改动. 添加新的模块? 这个模块就会直接被调用. 引入了新的页面引擎? 所有的东西都被连接好了, 直接就能跑, 不需要做任何事. 即使及给你的模块新添加了一个依赖, 默认情况下我们会帮你找到他并且为你注入进你的模块 - 而不需要你做任何配置.

* “Easily customisable” - even though “it just works”, there shouldn’t be any barriers that get in the way of customisation should you want to work the way you want to work with the components that you want to use. Want to use another container? No problem! Want to tweak the way routes are selected? Go ahead! Through our bootstrapper approach all of these things should be a piece of cake.

* "容易自己定制" - 虽然可以实现 "拿过来就能跑" 的这种效果, 但是如果你想要框架按照你自己当方式工作, 使用你自己想用的组件, 也不会有任何困难和障碍. 想要使用其他的容器? 没问题! 想要调整路由的匹配方式? 来吧! 通过我们的bootstrapper(引导程序) 处理这些事, 简直是小菜一碟.

* “Low ceremony” - the amount of “Nancy code” you should need in your application should be minimal. The important part of any Nancy application is your code - our code should get out of your way and let you get on with building awesome applications. As a testament to this it’s actually possible to fit a functional Nancy application into [one](https://twitter.com/Grumpydev/statuses/83442209294270464) [single](https://twitter.com/TheCodeJunkie/status/83284710901559296) [Tweet](https://twitter.com/Grumpydev/statuses/83495940048166912) :smiley:

* "不正式" - 你所构建的应用中的"Nancy Code(Nancy 框架的代码)" 应该是一个最小的集合. 任何Nancy应用中最重要的部分应该是你的代码 - 我们的代码不应该成为你构建你了不起的应用的路上的绊脚石. 我们真的可以做到在[一](https://twitter.com/Grumpydev/statuses/83442209294270464)[篇](https://twitter.com/TheCodeJunkie/status/83284710901559296)[Tweet](https://twitter.com/Grumpydev/statuses/83495940048166912)的篇幅之内, 让你学会并构建出一个能够正常运行的Nancy应用 :smiley:

* “Low friction” - when building software with Nancy the APIs should help you get where you want to go, rather than getting in your way. Naming should be obvious, required configuration should be minimal, but power and extensibility should still be there when you need it.

* "阻力小" - 当你使用Nancy构建软件的时候 API们应该帮助做到你想要的效果, 而不是档你的道. 命名应当是很浅显的, 需要配置的的方应该是最少的, 但是当你需要的时候应当是强有力的和并且有很高的可扩展性.  

Above all, creating an application with Nancy should be a pleasure, and hopefully fun! But without sacrificing the power or extensibility that you may need as your application grows.

综上所诉, 使用Nancy创建一个应用应当是一件很愉悦的事, 并且希望他是一件很有趣的事! 但是又不会牺牲框架的power(我也不太清楚这个power该咋翻译)和可扩展性, 当你的应用逐渐成长变大的时候, 你也许会需要用到这些方面.

## Creating your first Nancy application 使用Nancy创建你的第一个应用

Enough talk, let’s see some code! We are going to assume that you have [Nuget](http://nuget.org) installed and are using Visual Studio 2010, however, this works equally as well on [Mono](http://mono-project.com) (using version 2.10.2 or later) and [MonoDevelop](http://monodevelop.com). We’re going to build the ubiquitous “hello world” application using Nancy and Nancy’s ASP.NET hosting.

光说不练假把式, 让我们来看看怎么用代码创建你的第一个Nancy应用吧! 首先我们假定你已经安装了 [Nuget](http://nuget.org) 并且在使用 Visual Studio 2010编程, 当然, 如果你使用 [Mono](http://mono-project.com) (至少是 2.10.2 版本 ) 和 [MonoDevelop](http://monodevelop.com) 也行. 我们将要用Nancy在以ASP.Net作为宿主, 做一个牛X哄哄的 "hello world" 应用.  

1. If using Visual Studio 2012 or greater, install the [SideWaffle Template Pack for Visual Studio](http://sidewaffle.com/). Visual Studio 2010 users can install the [Nancy project templates](http://visualstudiogallery.msdn.microsoft.com/f1e29f61-4dff-4b1e-a14b-6bd0d307611a).
1. Create a new `Nancy empty project with ASP.NET host` if using SideWaffle. Create a new `Nancy Empty Web Application with ASP.NET Hosting` if using the Nancy Project templates.
1. Add a `Nancy module`, which is a standard C# class, and define a route handler for the root URL of the web application, by adding a small amount of code to the constructor:
1. Compile and run to see the result!
1. While recommended but not required, Use the NuGet Package Manager to check for any new Updates.

---

1. 如果你在用 Visual Studio 2012或者更高版本, 安装 [SideWaffle Template Pack for Visual Studio](http://sidewaffle.com/). 使用 Visual Studio 2010 的宝宝可以安装[Nancy project templates](http://visualstudiogallery.msdn.microsoft.com/f1e29f61-4dff-4b1e-a14b-6bd0d307611a).
1. 如果是用SideWaffle的话, 那就创建一个 `Nancy empty project with ASP.NET host`. 如果使用的Nancy项目模板的话, 那就创建一个 `Nancy Empty Web Application with ASP.NET Hosting`.
1. 添加一个 `Nancy module`, 其实就是一个标准的C# 类, 然后通过在构造函数中添加一小段代码, 为Url的根路径定义一个路由处理器:
1. 编译一下然后把网站跑起来, 看看效果怎么样!
1. 推荐使用NuGet包管理工具看看Nancy有没有更新, 当然这不是必需的.

The HelloModule.cs code  
代码我就不翻译了, 看不懂的可以出门右转了

```Csharp
public class HelloModule : NancyModule
{
    public HelloModule()
    {
        Get["/"] = parameters => "Hello World";
    }
}
```

It is important that you declare your module public, otherwise NancyFx is not able to discover your module.

把你的模块声明为public是很重要的哦, 否则NancyFx是没有办法找到你的模块的哟.  

## More Info 更多信息

* [[Why use NancyFX?|http://blog.jonathanchannon.com/2012/12/19/why-use-nancyfx/]]
* [[为什么要用Nancy|http://blog.jonathanchannon.com/2012/12/19/why-use-nancyfx/]]

---

<p align="center">[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 2. Exploring the Nancy module »|Exploring the Nancy Module]]</p>