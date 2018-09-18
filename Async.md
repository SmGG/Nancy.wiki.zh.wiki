# 异步

## 至少是 .NET 4.5

If you're getting the error:  
如果你得到以下报错:  

```
Operator '+=' cannot be applied to operands of type 'Nancy.BeforePipeline' and 'lambda expression'
操作符 "+=" 不能用于操作类型 'Nancy.BeforePipeline' 和 'lambda expression'
Cannot convert lambda expression to type 'Nancy.BeforePipeline' because it is not a delegate type
不能将 lambda 表达式转换为 'Nancy.BeforePipeline', 因为它不是一个委托类型
```

Confirm that your project is targeting .NET 4.5 before starting to use the async/await keywords.  
在开始使用 `async/await` 时, 确保你的项目框架是 .NET 4.5.

## Syntax 语法

Both the Before/After pipelines, and the main route delegates, can be specified as async. The syntax is *almost* identical to the sync code, but with the following changes:  
Before/After (之前/之后) 管道和主路由委托, 都能被生命为异步. 语法 *几乎* 和异步代码的写法一致, 但是有以下不太一样:  

* The before and after hooks take two parameters, context and a cancellation token, rather than just the context.
* The route definition has an additional boolean parameter, and the delegate takes two parameters, the captured params, and the cancellation token.

---

* 之前和之后的钩子函数带有两个参数, 上下文和一个取消令牌, 而不是只有一个是上下文.  
* 路由定义有一个额外的布尔参数, 委托接受两个参数, 捕获到的参数和取消令牌.  

## Syntax Example

```Csharp
public MainModule()
{
    Before += async (ctx, ct) =>
        {
            this.AddToLog("Before Hook Delay\n");
            await Task.Delay(5000);

            return null;
        };

    After += async (ctx, ct) =>
        {
            this.AddToLog("After Hook Delay\n");
            await Task.Delay(5000);
            this.AddToLog("After Hook Complete\n");

            ctx.Response = this.GetLog();
        };

    Get["/", true] = async (x, ct) =>
        {
            this.AddToLog("Delay 1\n");
            await Task.Delay(1000);

            this.AddToLog("Delay 2\n");
            await Task.Delay(1000);

            this.AddToLog("Executing async http client\n");
            var client = new HttpClient();
            var res = await client.GetAsync("http://nancyfx.org");
            var content = await res.Content.ReadAsStringAsync();

            this.AddToLog("Response: " + content.Split('\n')[0] + "\n");

            return (Response)this.GetLog();
        };
}
```

## Hot Tasks / 4.0 Support 启动的任务 / 4.0 支持

While there is nothing in the async support that *requires* 4.5 async/await (it's not used internally and still targets .net 4), we *do* expect that Tasks returned by routes to be "hot" (already started) If you choose to use this using only the TPL or using RX, please ensure every task that's returned from the delegates is hot, or the request will likely never return.  
虽然异步只支持 4.5 没什么(Nancy内部并不是4.5框架, 仍然支持 .net 4), 我们 *的确* 期望路由所返回的任务是已经 "预热的完毕的" (已经启动的), 如果你选择使用
TPL 或是 RX 异步编程框架, 请确保每个从委托中返回的任务是在运行的, 否则的话, 这个请求是不会有返回的.

---

<p align="center">[[« Part 3. Legacy Routing|Legacy Routing]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 5. Taking a look at the DynamicDictionary »|Taking a look at the DynamicDictionary]]</p>