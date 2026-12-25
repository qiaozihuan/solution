神秘的博弈论。

首先我们先考虑一个东西就是每个 $(A,B)$ 什么时候必胜。一个比较显然的假如 $\max(A,B)\ge2\times \min(A,B)$ 那么先手必胜。


证明比较简单，首先假设 $A>B$，那么如果 $(B,A\bmod B)$，是一个先手必败态，那么此时先手就可以将 $A\to A\bmod B$，如果不是，先手将 $A\to A\bmod B+B$，此时后手一定将只能将 $A\bmod B+B\to A\bmod B$，因为如果后手操作 $B$ 一定直接输。 

所以这种情况我们是很好判断的，然后就是 $\max(A,B)< 2\times \min(A,B)$，先默认 $A>B$，然后我们发现 $(A,B)\to(B,A-B)$ 实际上是最优的，其他操作都会使操作者输掉，那么就一直这么操作，直到 $A\ge 2\times B$（$B$ 不可能小于 $0$，而 $B=0$ 时也满足 $A\ge 2\times B$）。

然后就有可以判断先手必胜的代码：

```cpp

bool solve(int a,int b){
	if(a<b) return solve(b,a);
	if(a>=2*b) return 1;
	return 1-solve(b,a-b);
}
```

然后发现我们暴力求所有的先手必胜的情况肯定是会超时的，于是我们考虑只枚举一个数字，然后考虑求出另外一个数的取值范围。

现在有两个数 $(A,B)$：

1. 先手操作 $(A,B)$，然后如果 $(A\ge 2\times B)\Rightarrow (\frac{A}{B}\ge 2)$，那么先手必胜，否则变为 $(B,A-B)$。
2. 后手操作 $(B,A-B)$，然后如果 $B\ge 2\times(A-B)\Rightarrow (\frac{A}{B}\le\frac{3}{2})$，则后手必胜，否则变为 $(A-B,B-(A-B))$。
3. 先手操作 $(A-B,2\times B-A)$，然后如果 $(A-B\ge 2\times (2\times B-A))\Rightarrow (\frac{A}{B}\ge \frac{5}{3})$，那么先手必胜，否则变为 $(2\times B-A,2\times A-3\times B)$。
4. 如果 $\frac{A}{B}\le \frac{8}{5}$ 则后手必胜。
5. 如果 $\frac{A}{B}\ge \frac{13}{8}$ 则先手必胜。
6. $\dots$

一直这么推，我们发现没有判断胜负范围是越来越小的，胜负的两个界限分母分子都是斐波那契，且都是 $\frac{Fib(i+1)}{Fib(i)}$。有一个结论就是，如果 $i$ 足够大，$\frac{Fib(i+1)}{Fib(i)}$ 越趋近 $\frac{1+\sqrt{5}}{2}$。所以如果 $\frac{A}{B}\ge \frac{1+\sqrt{5}}{2}$ 先手必胜，否则后手必胜。

所以你对于每个数，可以得到另一个数的必胜取值范围，随便写一些就过了。

## 核心代码

```cpp

	int T=read();
	For(test,1,T){
		int l=read(),r=read();
		int L=read(),R=read();int ans=0;
		For(b,L,R){
			int p=ceil((1.0+sqrt(5.0))*b/2.0);
			if(p<=r){
				p=max(p,l);
				ans+=(r-p+1);
			}
		}
		For(a,l,r){
			int p=ceil((1.0+sqrt(5.0))*a/2.0);
			if(p<=R){
				p=max(p,L);
				ans+=(R-p+1);
			}
		}
		printf("Case #%lld: %lld\n",test,ans);
	}
```
