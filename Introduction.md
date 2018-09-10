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

While it’s hard to pin down exactly what it is, it’s a very emotive term after all, but the basic ideas behind it are:

* “It just works” - you should be able to pick things up and use them without any mucking about. Added a new module? That’s automatically discovered for you. Brought in a new View Engine? All wired up and ready to go without you having to do anything else. Even if you add a new dependency to your module, by default we’ll locate that and inject it for you - no configuration required.
* “Easily customisable” - even though “it just works”, there shouldn’t be any barriers that get in the way of customisation should you want to work the way you want to work with the components that you want to use. Want to use another container? No problem! Want to tweak the way routes are selected? Go ahead! Through our bootstrapper approach all of these things should be a piece of cake.
* “Low ceremony” - the amount of “Nancy code” you should need in your application should be minimal. The important part of any Nancy application is your code - our code should get out of your way and let you get on with building awesome applications. As a testament to this it’s actually possible to fit a functional Nancy application into [one](https://twitter.com/Grumpydev/statuses/83442209294270464) [single](https://twitter.com/TheCodeJunkie/status/83284710901559296) [Tweet](https://twitter.com/Grumpydev/statuses/83495940048166912) :smiley:
* “Low friction” - when building software with Nancy the APIs should help you get where you want to go, rather than getting in your way. Naming should be obvious, required configuration should be minimal, but power and extensibility should still be there when you need it.

Above all, creating an application with Nancy should be a pleasure, and hopefully fun! But without sacrificing the power or extensibility that you may need as your application grows.

## Creating your first Nancy application

Enough talk, let’s see some code! We are going to assume that you have [Nuget](http://nuget.org) installed and are using Visual Studio 2010, however, this works equally as well on [Mono](http://mono-project.com) (using version 2.10.2 or later) and [MonoDevelop](http://monodevelop.com). We’re going to build the ubiquitous “hello world” application using Nancy and Nancy’s ASP.NET hosting.

1. If using Visual Studio 2012 or greater, install the [SideWaffle Template Pack for Visual Studio](http://sidewaffle.com/). Visual Studio 2010 users can install the [Nancy project templates](http://visualstudiogallery.msdn.microsoft.com/f1e29f61-4dff-4b1e-a14b-6bd0d307611a).
1. Create a new `Nancy empty project with ASP.NET host` if using SideWaffle. Create a new `Nancy Empty Web Application with ASP.NET Hosting` if using the Nancy Project templates.
1. Add a `Nancy module`, which is a standard C# class, and define a route handler for the root URL of the web application, by adding a small amount of code to the constructor:
1. Compile and run to see the result!
1. While recommended but not required, Use the NuGet Package Manager to check for any new Updates.

The HelloModule.cs code

```c#
public class HelloModule : NancyModule
{
    public HelloModule()
    {
        Get["/"] = parameters => "Hello World";
    }
}
```
It is important that you declare your module public, otherwise NancyFx is not able to discover your module.

## More Info

* [[Why use NancyFX?|http://blog.jonathanchannon.com/2012/12/19/why-use-nancyfx/]]

***

<p align="center">[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 2. Exploring the Nancy module »|Exploring the Nancy Module]]</p>