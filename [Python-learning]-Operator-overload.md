- refer: https://overiq.com/python/3.4/operator-overloading-in-python/

Python可以复写 操作符
比如想要复写 **+**, 就在类中复写对应的 __add__ 就可以了
这也是为什么，两个int相加，得到的是数字的相加，而两个字符串相加，得到的是字符串的拼接

|Operator | Special Method				| Description				|
|--		  | --							|       --                    |
|+		 | __add__(self, object)		| Addition                  |
|-		 | __sub__(self, object)		| Subtraction               |
|*		 | __mul__(self, object)		| Multiplication            |
|**		 | __pow__(self, object)		| Exponentiation            |
|/		 | __truediv__(self, object)	| Division                  |
|//		 | __floordiv__(self, object)	| Integer Division          |
|%		 | __mod__(self, object)		| Modulus                   |
|==		 | __eq__(self, object)			| Equal to                  |
|!=		 | __ne__(self, object)			| Not equal to              |
|>		 | __gt__(self, object)			| Greater than              |
|>=		 | __ge__(self, object)			| Greater than or equal to  |
|<		 | __lt__(self, object)			| Less than                 |
|<=		 | __le__(self, object)			| Less than or equal to     |
|in		 | __contains__(self, value)	| Membership operator       |
|[index]	 | __getitem__(self, index)		| Item at index         |
|len()	 | __len__(self)				| Calculate number of items |
|str()	 | __str__(self)				| Convert object to a string|