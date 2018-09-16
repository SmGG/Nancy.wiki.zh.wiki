# `DynamicDictionary` 动态字典, 了解一下

The `DynamicDictionary` is a dynamic type with dictionary-like behaviors, but there is a lot more to it under the covers and it's a big part of what helps Nancy provide a terse syntax in many places. The most obvious place is in the lambda expression that forms the route action. Any captured values from the request will be put into a DynamicDictionary and passed into the action for the route.  
`DynamicDictionary` 动态字典是一个动态类型的有像字典一样的行为, 但是在表面之下还有很多东西, 它是保障Nancy在很多地方能够使用简洁语法的重要组成部分.

With the DynamicDictionary you are able to access the values using a standard indexer approach or by using the name of the captured value just as a normal property. Both produce the same result; it all comes down to personal preference.  
有了 `DynamicDictionary` 你就可以使用标准的索引器来获取值, 或者是使用捕获的值作为一个正常的属性. 两者都能达到相同的效果; 如何选择全凭个人喜好.

```Csharp
Get["/hello/{name}"] = parameters => {
    return "Hello " + parameters.name;
};

Get["/goodbye/{name}"] = parameters => {
    return "Goodbye " + parameters["name"];
};
```

It is worth noting that if you prefer accessing captured properties via a normal property you must assign the capture group a valid C# identifier (i.e.: one that starts with an alphabetic character). There's no restriction on the name of the DynamicDictionary instance specified in your handler signature, but Nancy borrows a convention from functional programming whereby the underscore (_) indicates the value is not used:  
值得注意的是, 如果你想要通过普通属性的方式来获取捕获到的属性时, 你必须把捕获组分配给一个有效的C#标识符 (例如: 一个以字母开头的). 处理签名中所声明的 `DynamicDictionary` 实例并没有严格的命名规则, 但是Nancy借鉴了面向过程编程方法中的一个转换方式, 当你使用下划线(_)时, 会标明这个值没有被用到:  

```Csharp
// Underscore indicates that our method doesn't use the parameters object.  
Get["/hello"] = _ => {
    return "Hello, World!";
};

// whereas in this method we're using the DynamicDictionary so we give it a proper name.
Get["/hello/{name}"] = parameters => {
    return "Hello, " + parameters.name;
};
```

The stored values can explicitly or implicitly be cast to most of the primitive types and a special property, called `HasValue` can be checked to determine if a value has been assigned or not. The values also implement the `IEquatable<>` and `IConvertible` interfaces.  
动态类型字典用存储的值可以被现实的或者隐士的转换为主要的类型和特定的属性, 调用 `HasValue` 方法可以检查这个值有没有被赋值. 储存的值也实现 `IEquatable<>` 和 `IConvertible` 接口.

<p align="center">[[« Part 4. Async|Async]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Documentation overview|Documentation]]&nbsp;&nbsp;—&nbsp;&nbsp;[[Part 6. The before and after module hooks »|The before and after module hooks]]</p>