使用Object.keys方法获取对象所有key，再通过Key获取具体对象的值；
<pre>

   var list = {
	a: "a",
	b: "b",
	c: "c"
    };
  
    Object.keys(list).map((name, index) => {
	return(<p key={index}>{list[name]}</p>);
    })

</pre>