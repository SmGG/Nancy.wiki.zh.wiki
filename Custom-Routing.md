# 自定义路由

## More Info 更多信息

<http://www.philliphaydon.com/2013/04/09/nancyfx-implementing-your-own-routing/>

---

## 上面链接的正文

With the up and coming release of 0.17 of NancyFX, the routing has been completely rewritten, and now it's super easy to implement your own routing. So I'm going to show you how.

随着 NancyFx 0.17 版本的发布, 路由被完全重写, 现在实现你自己的路由规则变得十分简单, 所以接下来我会向你展示如何实现自定义路由.

## How it works 路由是如何工作的

The routing works by defining a route:
像下面这样定义路由

```Csharp
   Get["/products/{id}"]
```

The route is then broken up into segments:
路由会被分割成几个片段

1. `products`
2. `{id}`

Each segment is checked against a Node Condition in the TrieNodeFactory like so  
每个片段都会与 TrieNodeFactory 中的节点条件相匹配, 如下

```Csharp
    if (segment.StartsWith("(") && segment.EndsWith(")"))
    {
        return new RegExNode(parent, segment, this);
    }
```

When a request comes in, the segment is compared to the node for a match and returns `true/false` + the captured parameter.  
当一个请求到来时, 片段会与节点详匹配并且返回 `true/false` 和捕获的参数

These are a bunch of conditions for checking different nodes, currently Nancy supports out of the box the following nodes.  
有一堆条件来检查不同的节点 当前Nancy框架所自带节点如下.

## Existing Nodes 存在的节点

This is brief description of the existing nodes that currently exist in 0.17.  
这是0.17版本Nancy自带的节点的简单介绍

### CaptureNode 捕获节点

This node captures `{foo}`, or basically any value defined in the segment.  
这个节点可以捕获诸如 `{foo}` 的片段, 或者是任何这个片段内定义的值

### CaptureNodeWithDefaultValue 有默认值的捕获节点

Similar to `CaptureNode`, `{foo?defaultValue}`, allows you to capture any value, with a default value should the value not exist.  
与捕获节点相似 `{foo?defaultValue}`, 允许你捕获任何值, 当不存在值的时候默认值就会生效.

### GreedyCaptureNode 贪婪捕获节点

This is like the be-all-end-all node `{greedy*}`. It will capture anything in the current segment and onward. Although other segments are still checked. I would think it's rare to ever need this node.  
这个节点写成这样 `{greedy*}`. 它会捕获当前片段及以后的所有内容. 虽然其他的片段也依然会被比较. 我认为这个节点的使用是十分罕见的.

### LiteralNode 纯文本节点

If nothing else is captured in any other node, then likely hood it's a literal value, this will just capture the segment as is, non-capturing, its just a match or non-match.  
如果这个片段没有被其他任何的节点捕获到, 那么这可能就是一个纯文本的值, 捕获结果就是这个片段本身, 捕获不会被分配非任何参数, 只会返回是否匹配.

### OptionalCaptureNode 可选捕获节点

This is like the `CaptureNode` and `CaptureNodeWithDefaultValue`, but it just makes the segment as optional. It can or cannot exist, if it exists it's captured.  
这个与 `CaptureNode` 和 `CaptureNodeWithDefaultValue` 相似, 但是它会让这个片段成为一个可选项. 这个片段可以存在也可以不存在, 如果存在就会被捕获

### RegExNode 正则节点

Wooo Regular Expression support! `(?<foo>\d{2,4})` is a named capture that will find an numeric value between 2-4 digits long, in the segment.  
哦吼...支持正则表达是哦! 例如正则表达式 `(?<foo>\d{2,4})` 就是一个有命名分组的正则表达式捕获节点, 它会在片段中匹配到2-4位的数值, 并传递给参数 `foo`. 

### GreedyRegExCaptureNode 贪婪正则表达式节点

The `GreedyRegExCaptureNode` is a little more complicated, it's a mix between the `RegExNode` and `GreedyCaptureNode`, and supports any number of segments in a regular expression match. i.e `^(?:(?<id>videos/\d{1,10})(?:/{0,1}(?<slug>.*)))$` will match `videos/123` or `videos/123/some-slug-url`.  
贪婪正则表达式节点有点复杂, 他是 `RegExNode` 和 `GreedyCaptureNode` 的混合, 支持多个片段的正则表达式匹配. 例如 `^(?:(?<id>videos/\d{1,10})(?:/{0,1}(?<slug>.*)))$` 将会匹配 `videos/123` 或者 `videos/123/some-slug-url`.

### RootNode 根节点

This node simply dictates that this is the very start of the route segments, the very root. Effectively its `/`  
这个节点只会检测到路由最开始的片端, 最根级的. 在 `/` 时生效.

## Implementing your own Node 实现你自己的路由节点

So we're going to create a route constraint. Our node will look like `[foo:even]`, we're saying that the segment will be captured, only if the value is an even number, anything else and it wont match.  
接下来我们就要来写一个路由约束了. 我们的最终想要的节点会是这样 `[foo:even]`, 当片段中的值是一个奇数的时候才会被捕获到, 其他任何东西都不行.

So we create a class and inherit `TrieNode`  
首先我们写一个集成于 `TrieNode` 的类.

```Csharp
    public class CapturedOddEvenNode : TrieNode
    {
        public CapturedOddEvenNode(TrieNode parent, string segment, ITrieNodeFactory nodeFactory)  
            : base(parent, segment, nodeFactory)
        {
        }

        public override SegmentMatch Match(string segment)
        {
            throw new NotImplementedException();
        }

        public override int Score
        {
            get { throw new NotImplementedException(); }
        }
    }
```

The first thing we want to do is prepare the segment, so in the ctor we are going to trim the `[]` values off the start/end of the segment and, then split the remaining value by `:` as the name on the left, and the condition on the right.  
开始的开始, 我们需要做的是对这个需要使用的片段进行处理, 所以在构造函数中, 我们将要把片段开始/结尾处的 `[]` 给过滤掉, 接着把剩下的值以 `:` 作为分割, 左侧的值放到作为片段名称, 右侧的值作为片段条件存储起来.

```Csharp
    private string segmentName;
    private bool shouldBeEven;

    public CapturedOddEvenNode(TrieNode parent, string segment, ITrieNodeFactory nodeFactory)
        : base(parent, segment, nodeFactory)
    {
        this.ExtractParameterName();
    }

    private void ExtractParameterName()
    {
        var innerSegment = this.RouteDefinitionSegment.Trim('[', ']');
        var segmentSplit = innerSegment.Split(':');

        this.segmentName = segmentSplit[0];
        this.shouldBeEven = segmentSplit[1] == "even";
    }
```

Next we need to implement the match. Here we want to check the value and condition:  
接下来, 我们需要实现匹配的函数. 在这里我们想要检查值和条件:

The value is not a number = no match  
值不是数字 = 不匹配  
The value is an odd number and the condition is it should be odd = match  
值是一个偶数并且条件是应该是偶数 = 匹配  
The value is an even number and the condition is it should be even = match  
值是一个奇数并且条件是应该是奇数 = 匹配  
Else the condition is not met so its a no match  
否则条件不满足所以不匹配  

```Csharp
    public override SegmentMatch Match(string segment)
    {
        int numericValue;

        if (!int.TryParse(segment, NumberStyles.Integer, CultureInfo.InvariantCulture, out numericValue))
        {
            return SegmentMatch.NoMatch;
        }

        if ((numericValue%2 == 0 && shouldBeEven) ||
            (numericValue%2 != 0 && !shouldBeEven))
        {
            var match = new SegmentMatch(true);
            match.CapturedParameters.Add(segmentName, numericValue);

            return match;
        }

        return SegmentMatch.NoMatch;
    }
```

Lastly we need to implement the `Score`. The score is used in the scenario when two routes have two matches, the summed total of the score for all segments becomes the weight deciding which route wins. Highest score of the two or more matches wins.  
最后, 我们需要实现 `Score` 函数. 当请求与多个路由相匹配的时候, 所有片段的分数和会成为判定那个路由获胜的关键. 分数最高的路由会获胜.

We will set it to `100`.  
我们暂时把这个分数设置为 `100`.  

```Csharp
    public override int Score
    {
        get { return 100; }
    }
```

Our final Node looks like so:  
我们最终的节点如下:  

```Csharp
    public class CapturedOddEvenNode : TrieNode
    {
        private string segmentName;
        private bool shouldBeEven;

        public CapturedOddEvenNode(TrieNode parent, string segment, ITrieNodeFactory nodeFactory)
            : base(parent, segment, nodeFactory)
        {
            this.ExtractParameterName();
        }

        private void ExtractParameterName()
        {
            var innerSegment = this.RouteDefinitionSegment.Trim('[', ']');
            var segmentSplit = innerSegment.Split(':');

            this.segmentName = segmentSplit[0];
            this.shouldBeEven = segmentSplit[1] == "even";
        }

        public override SegmentMatch Match(string segment)
        {
            int numericValue;

            if (!int.TryParse(segment, NumberStyles.Integer, CultureInfo.InvariantCulture, out numericValue))
            {
                return SegmentMatch.NoMatch;
            }

            if ((numericValue%2 == 0 && shouldBeEven) ||
                (numericValue%2 != 0 && !shouldBeEven))
            {
                var match = new SegmentMatch(true);
                match.CapturedParameters.Add(segmentName, numericValue);

                return match;
            }

            return SegmentMatch.NoMatch;
        }

        public override int Score
        {
            get { return 100; }
        }
}
```

## Implementing your own factory 实现你自己的工厂

You're required to implement your own factory to call the new Node, this is super easy because we can just inherit the existing one.  
为了调用刚写的节点, 你需要实现你自己的工厂, 这也很简单, 因为我们可以直接实现系统中存在的 `TrieNodeFactory`  

Create a new `Factory` called `CustomTrieNodeFactory` and implement `TrieNodeFactory`  
创建一个新的 `Factory` 命名为 `CustomTrieNodeFactory` 并实现 `TrieNodeFactory`  

```Csharp
    public class CustomTrieNodeFactory : TrieNodeFactory
    {
        public override TrieNode GetNodeForSegment(TrieNode parent, string segment)
        {
            if (parent == null)
            {
                return new RootNode(this);
            }

            if (segment.StartsWith("[") && segment.EndsWith("]") && segment.Contains(":"))
            {
                return new CapturedOddEvenNode(parent, segment, this);
            }

            return base.GetNodeForSegment(parent, segment);
        }
    }
```

You can see that the first condition is that I check that the parent is `null`, that's because the first segment is always the root node, all segments after that are out implementation. The condition is checked in the base call, but we want to check before we run out code.  
你可以看到第一个条件是, 检测到父节点是否为 `null`, 因为第一个片段将始终是根节点, 所有的之后的片段都有了实现. 这个条件已经在基类中进行了检查, 但是我们需要在我们的代码运行前进行一下这个检查.  

```Csharp
    if (parent == null)
    {
        return new RootNode(this);
    }
```

So by checking its null, we return a RootNode, then the call comes in the second time, it will have a parent node, and then check to see if the segment starts/ends with our criteria.  
所以, 当第一次检测到 `parent` 为空时, 我们返回根节点, 当第二次调用的时候, 就会有一个父节点, 这时候检查是否以为我们的条件开始和结束.  

## Wiring up the new factory 给工厂接通电源

Lastly we need to wire up the factory in the bootstrapper, we can do this by overriding the `NancyInternalConfiguration` property and overriding the `TrieNodeFactory` property with our custom type like so:  
最后的最后, 我们需要在启动程序里注册刚刚添加的工厂, 我们可以通过哦重写 `NancyInternalConfiguration` 属性, 用我们的自定义的类型重写 `TrieNodeFactory` 属性, 如下:

```Csharp
    protected override NancyInternalConfiguration InternalConfiguration
    {
        get
        {
            return NancyInternalConfiguration.WithOverrides(config =>  
            {
                config.TrieNodeFactory = typeof (CustomTrieNodeFactory);
            });
        }
    }
```

Bam, that's it!  
啊哈, 就是这样!  

## Does it work? 好使不好使呢?

So if we create a new `Module` called `TestModule` and implement two routes:  
接下来, 我们新建一个模块 `TestModel` 来测试一下, 实现两个路由.

```Csharp
    Get["/test/[oddNumbersRawr:odd]"] = _ =>
    {
        return "I love odd numbers! Like: " + _.oddNumbersRawr;
    };
```

Running up the project and entering a with an odd number  
Pretty sweet!  
But if we enter the URL with an even number  
BAM page not found, because it didn't match the condition!  
That's really all there is to it. You can create any type of custom routing you like.  

让项目跑起来, 然后输入一个偶数  
完美!  
如果我们在URL中输入一个奇数  
啊哈..找不到页面, 因为不符合条件!  
这就是所有需要做的事了. 你可以创建任何你想要自定义的路由了.

---

<p align="center">[[« Part 3. Defining Routes|Defining Routes]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 3. Legacy routing »|Legacy routing]]</p>