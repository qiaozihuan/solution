首先为了更方便地描述，我们约定：

- 用大写字母表示一个合法括号序列；
- “展平括号序列 $S$”表示将括号序列 $S$ 变成平铺括号序列，$f(S)$ 表示展开 $S$ 的最小操作数；
- “嵌套括号序列 $S$”表示将括号序列 $S$ 变成嵌套括号序列，$d(S)$ 表示嵌套 $S$ 的最小操作数。

容易发现，$f(\textcolor{red}{\texttt{()}})=d(\textcolor{red}{\texttt{()}})=0$。

要展平 $B=\texttt{(}A\texttt{)}$，那么就要嵌套 $A$，才能一步到位展平 $B$。即：$f(B)=d(A)+1$。

要嵌套 $B=A_1A_2A_3\cdots A_x$，其中 $\forall i:1\le i\le x$，$A_i=\texttt{(}S\texttt{)}$ 或者 $A_i=\texttt{()}$，那么就要依次进行以下操作：$\forall i:1\le i\le x$，展平 $A_i$，这样才能直接嵌套 $B$。即：$d(B)=(\sum_{i=1}^x f(A_i))+1$。

我们发现展平操作和嵌套操作互为逆操作，也就是说如果 $A$ 通过一系列操作变成 $B$，那么 $B$ 一定能通过相反顺序的逆操作变成 $A$。

我们考虑下面的情形（其中连续的一段 $\texttt{.}$ 表示一个合法括号序列）：

$$A=\texttt{(\textcolor{red}{...})\textcolor{orange}{(....)(.)}\textcolor{blue}{(...)(..)}(\textcolor{green}{....})}\\B=\texttt{(\textcolor{red}{...})\textcolor{orange}{(...)(..)}\textcolor{blue}{(.......)}(\textcolor{green}{....})}$$

那么我们发现，如果存在两段合法括号序列 $C$ 是 $A$ 的子串、$D$ 是 $B$ 的子串（比如上面 $A$ 和 $B$ 相同颜色的彩色子串），满足 $C$ 在 $A$ 中的位置和 $D$ 在 $B$ 中的位置相等，并且不存在 $S$ 是 $C$ 的子串、$T$ 是 $D$ 的子串满足上述条件，那么记这个条件为条件 $p$，从 $C$ 转换到 $D$ 一定需要有展平 $C$ 的操作才能转换成 $D$。这样我们只需要分别展平 $C$ 和 $D$ 即可，操作数为 $f(C)+f(D)$。最终的总操作数就是对于所有满足条件 $p$ 的子串 $C$ 和 $D$，$\sum (f(C)+f(D))$。

对于输入的括号序列 $A$ 和 $B$，每个字符只会被处理常数次，所以时间复杂度为 $\mathcal O(n)$。

以下是我的 AC 代码。实际上我写了[三份代码](https://www.luogu.com.cn/discuss/1139748)，但是只有下面这一个能 AC，我也不知道为什么。

```cpp
#include <cstdio>
//next1 和 next2 分别存储序列 A 和 B 每个左括号对应的右括号的下标
//我的下标从 0 开始
//stack 是栈，为了匹配括号而设置，t 是栈顶
int next1[1000001], next2[1000001], stack[500001], n, c, t;
int f(const int*, int, int);
int d(const int *next, int l, int r){
	if (l + 2 == r){//() 序列无需嵌套
		//因为 () 也是平铺括号序列，但是我的 f 函数调用 d 时默认是需要再进行一次嵌套操作的
		//为了抵消这次操作，我在这返回 -1
		return -1;
	}
	while (l + 2 < r && next[l] + 1 == r){//(A) 形式的序列
		++l;
		--r;
	}
	return l + 2 != r ? f(next, l, r) + 1/*不是嵌套括号序列*/ : 0/*已经是嵌套括号序列但不是平铺括号序列*/;
}
int f(const int *next, int l, int r){
	if (l + 2 == r){//() 序列无需展平
		return 0;
	}
	int sum = 0, j;
	for (int i = l; i < r; ){
		j = d(next, i, next[i] + 1);//分别展平
		sum += j < 0 ? 0 : j + 1;
		i = next[i] + 1;
	}
	return sum;
}
//work 处理分割满足条件 p 的括号序列
int work(int l, int r){
	if (l == r){//序列为空
		return 0;
	}
	int i = l, sum = 0;
	while (i < r){
		if (next1[i] == next2[i]){//处理到 (A) 转换成 (B) 的形式，向内递归一层
			sum += work(i + 1, next1[i]);
			i = next1[i] + 1;
		}
		else{
			//处理满足条件 p、子串第一个左括号从原来的 i 开始的子串
			//我采用的是分别展开的方式
			int j = next2[i] + 1;
			sum += f(next1, i, next1[i] + 1) + f(next2, i, j);
			i = next1[i] + 1;
			while (i != j){
				while (i < j){
					sum += f(next1, i, next1[i] + 1);
					i = next1[i] + 1;
				}
				while (i > j){
					sum += f(next2, j, next2[j] + 1);
					j = next2[j] + 1;
				}
			}
		}
	}
	return sum;
}
int main(){
	scanf("%d", &n);
	getchar();
	for (int i = 0; i < n; ++i){
		(c = getchar() & 1) ? (next1[stack[--t]] = i) : (stack[t++] = i);
	}
	getchar();
	for (int i = 0; i < n; ++i){
		(c = getchar() & 1) ? (next2[stack[--t]] = i) : (stack[t++] = i);
	}
	printf("%d", work(0, n));
	return 0;
}
```

---

题外话：有没有大佬帮忙调一下[这三份代码](https://www.luogu.com.cn/discuss/1139748)，求求了，解决了问题必关。
