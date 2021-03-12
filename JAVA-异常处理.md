异常Exception：

这部分的意义在于，当在非受检异常下，系统报错时，我们可以自定义一些提示信息，或处理方法。


分为受检异常
非受检异常（即运行时的异常）
* 	不会在代码上飘红线
* 	不需要必须处理（try-catch）

格式：
`	Try{`
        `}`
	`Catch{`
          `Exception x`
        `}`
	`Finally{：`
	`//必然执行的异常统一处理出口`
		`○ 用来释放（非内存模块）`
	`//无论是否发生异常，finally必然执行。`
		`○ 除非无内存、停电etc`
		`○ 除非catch中有退出JVM指令`
		`System.exit (status:0);`
	`}`
	
	
	
	以上代码的执行流程：
	Age = 18 -> return =？ -> age = 28 -> return age = 28
	最后打印了28.
		○ 属于引用数据类型
		○ 改变的是堆内存中的数值
		○ 备份的是地址，不是值
	
	
	
	在try中，a=10为备份a的返回值，a=10依旧存在
	最后打印了10.
		○ 属于基本数据类型
		○ 改变的是栈内的值，
		○ 备份的是返回值（a=10）

Throws:
传参导致的异常

Throw （rarely use）：
主动扔的异常。通过出错误的方式告诉上级传参的不合理。

	RuntimeException e = new RuntimeException("xxx";
	Throw e;
