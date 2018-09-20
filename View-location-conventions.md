# 定位视图

While rendering a view is as simple as invoking the View indexer on the `NancyModule` class, there is quite a lot going on “under the hood” to attempt to locate the correct view template, based on the information provided. This “under the hood” work is actually achieved using a series of “view location conventions”.  
虽然渲染视图看起来只需要在 `NancyModule` 中执行视图索引器就可以, 很简单, 但是实际上在底层为了能根据提供的信息, 获取正确的视图模板做了很多事. 这个 "地下工作" 实际上是使用一系列的 "视图定位转换" 实现的.

The conventions themselves are quite simple. Each convention uses the available “hints”, such as view name, model type and view location context, and produces a series of potential view template names/locations. Nancy will iterate over the conventions, in the order they have been defined, until a view template is located, or until there are no more conventions to use.  
转换的本身是很简单的. 每个转换使用有可用的 "暗示", 例如视图名称, 模型类型和视图位置上下文, 生成一系列潜在的视图模板名称/位置. Nancy 将按照他们的定义顺序遍历所有的转换方式, 直到定位到一个视图模板, 或者所有的转换方式都被遍历了一遍.

## Taking a look at the default conventions 默认搭载的转换

A view location convention is defined by a function of the type `Func<string, dynamic, ViewLocationContext, string>`, and the default conventions that are shipped with Nancy are as follows:  
视图定位转换被定义为一个类型为 `Func<string, dynamic, ViewLocationContext, string>` 的函数, Nancy 默认情况下搭载的的转换如下:  

### Root Convention 根路径转换

```Csharp
(viewName, model, viewLocationContext) => {
    return viewName;
}
```

This convention will basically look for the view in the root of your application. However, if the view name does contain a relative path, the view name will actually point to that path, relative the root of the application, e.g for view `admin/index` it will look for the view in `admin/index`.  
这个转换将会在应用的根级路径下寻找视图. 然而, 如果如果视图名称中包含相对路径, 那么视图名称将会指向那个路径, 相对于应用根级的路径, 例如, 视图 `admin/index` 将会在路径 `admin/index` 下查找相应视图.

### Views Folder Convention 视图文件夹转换

```Csharp
(viewName, model, viewLocationContext) => {
    return string.Concat("views/", viewName);
}
```

This should be pretty self explanatory; Nancy will look for the view in a views folder located in the root of the application. Again, if you have specified a relative path in your view name, Nancy will look for the view in the path, relative to the views folder, e.g for view `admin/index` it will look for the view in `views/admin/index`.  
**Note:** do not be alarmed by the use of the hard coded “/” path separator; these are a kind of “virtual” path, rather than physical file system paths, and they always use “/” as a separator.  
顾名思义, Nancy将会在一个根级应用的视图文件夹下寻找视图. 再次说明, 如果你在视图名称中声明了相对路径, 那么 Nancy 将会在此路径下寻找视图, 此路径相对于视图文件夹, 例如, 对于 `admin/index` 将会寻找视图 `views/admin/index`.  
**注意:** 不要被 使用 "/" 作为路径分隔符吓到, 这些知识一种 "虚拟的" 路径, 不像物理文件路径, 他们总是会使用 "/" 作为分割符.  

### Views and Module Path Convention 视图文件夹和模块路径转换

```Csharp
(viewName, model, viewLocationContext) => {
    return string.Concat("views/", viewLocationContext.ModulePath, "/", viewName);
}
```

This convention looks a bit more complicated, but it’s really still quite simple. What this is doing is looking for the view, inside a sub-folder of the views folder, where the sub-folder has the same name as the `modulePath` of the module that is being used to execute the current request. So for the view `index` in a module with a path `products` it will look for the view in `views/products/index`. Again, if the view name contains a relative path, Nancy will look in the path relative to the `views/modulePath folder`, e.g for view `admin/index`, in a module with a path products, it will look for the view in `views/products/admin/index`.  
这个路径转换看上去有点复杂, 但实际上还是很简单的. 实际上它在做的是在一个子视图目录下寻找视图, 这个子目录和 `modulePath`  名字相同, `modulePath` 是被用来处理执行当前请求的模块路径. 所以对于一个有着 `products` 模块路径的视图 `index` 来说, 最终会在 `views/products/index` 路径下寻找视图. 再次说明, 如果视图名称中包含相对路径, Nancy 将会在相对于 `views/modulePath` 苜蓿下寻找视图, 例如, 对于视图 `admin/index` , 如果他在 `products` 模块路径下, 最终会在 `views/products/admin/index` 下寻找视图.

### Module Path Convention 模块路径转换

```Csharp
(viewName, model, viewLocationContext) => {
    return string.Concat(viewLocationContext.ModulePath, "/", viewName);
}
```

This convention looks for the view inside of a folder with the same name as the modulePath that is located in the root of the application.  
这个转换将会在相对于应用根路径的模块路径目录下寻找相应的视图.

### Module Name Convention 模块名称转换

```Csharp
(viewName, model, viewLocationContext) => {
    return string.Concat(viewLocationContext.ModuleName, "/", viewName);
}
```

This convention looks for the view inside of a folder with the name of the module, but with the suffix _Module_ trimmed of, that is located in the root of the application.  
这个转换将会在相对于应用根路径的目录名为过滤掉 _Module_ 的模块名的目录下寻找视图.

### Views and Module Name Convention 视图文件夹名模块名转换

```Csharp
(viewName, model, viewLocationContext) => {
    return string.Concat("views/", viewLocationContext.ModuleName, "/", viewName);
}
```

This convention looks for the view inside of a folder with the name of the module, but with the suffix _Module_ trimmed of, that is located in the views folder of the application.  
这个转换会在相对于应用根路径的一个视图目录内, 在目录名为过滤掉 _Module_ 的模块名的目录下寻找视图.

## Deriving view name from the model type 从模型名称中推断视图名称

If you do not provide a view name and only send in the model, then Nancy will derive the view name from the name of the model type. If the name of the model ends with `Model` then it will be stripped off.  
如果你只是返回了一个模型, 并没有提供视图名称, 那么 Nancy 会通过模型推断视图的名称. 如果模型的名称以 `Model` 结尾, 那么Model会被过滤掉.  

* `Customer` model type name -> `Customer` view name
* `CustomerModel` model type name -> `Customer` view name

---

* `Customer` 模型类型名 -> `Customer` 视图名
* `CustomerModel` 模型类型名 -> `Customer` 视图名

## Defining custom conventions 定义自定义转换

The default conventions definitely won’t suit the need of all applications, or perhaps not always suit your personal preference on where views should be stored. For these scenarios the view conventions, as with everything else in Nancy, are overridable.  
默认的转换并不会适用于所有的应用, 也许不总是适用于你个人习惯于将视图存储在的位置. 在这种情况下, 就行 Nancy 中所有的其他东西一样, 都是可以重写的.

To do this, you will need to create a custom bootstrapper and add your conventions (using the function signature described earlier) to the `Conventions.ViewLocationConventions` collection.  
想要重写视图定位, 你需要创建一个自定义的 bootstrapper 并且把你自己的转换(函数类型和之前所说的一样) 添加到 `Convention.ViewLocationConventions` 集合中.

For example:  
例如:

```Csharp
public class CustomConventionsBootstrapper : DefaultNancyBootstrapper
{
    protected override void ApplicationStartup(TinyIoCContainer container, Nancy.Bootstrapper.IPipelines pipelines)
    {
        this.Conventions.ViewLocationConventions.Add((viewName, model, context) =>
        {
            return string.Concat("custom/", viewName);
        });
    }
}
```

This would add a view location convention which would look for the view inside of a folder called custom that should be located at the root of the application.  
这样就添加一个相对于应用根路径的 custom 视图目录, 这样在视图转换的时候就会去这个文件夹下查找视图.

The `ViewLocationConventions` collection is a standard list that can be modified, using the normal operators it provides. This enables you to do things such as deleting the default conventions or changing the order in which conventions are invoked.  
`ViewLocationConventions` 集合是一个标准的 List 集合, 这样你就可以使用常用的操作方法对其进行修改. 比如, 你可以删除一些默认的转换, 或者是改变默认转换的执行顺序.

### Note 注意: 

You can also call `.Insert(0, *convention*)` as well so that it is evaluated first, before all others. Then the existing View Conventions can be used as fall-backs.  
你可以调用方法 `.Insert(0, *convention*)` , 这样它就会在所有的其他方法之前执行. 所有存在的视图转换就会被当作备用.  

## Defining your own conventions using IConventions 使用IConventions定义你自己的转换

You can also create a class that implements the `IConvention` interface and in the `Initialise` method you add you conventions to the `ViewLocationConventions` property of the conventions that are passed in.  
你也可以实现接口 `IConvention` , 然后在 `Initialise` 方法中将你的转换添加到 `ViewLocationConventions` 属性中, 这样转换就可以被系统识别了.  

Nancy will locate all implementation of the interface and wire up the conventions, before they are passed onto the `ConfigureConventions` method of the bootstrapper.  
Nancy 会找到所有实现了接口的方法, 在传入到 bootstrapper 的方法 `ConfigureConventions` 之前把所有的转换都绑到一起.

---

<p align="center">[[« Part 10. Tips for Implementing your own View Engine|Implementing a View Engine]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 12. Localization »|Localization]]</p>