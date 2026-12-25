提供一个 $O(n\ln n)$ 的无脑容斥。
## 题解
（以下默认 $n<m$）\
$\operatorname{lcm}$ 不好处理，所以把 $\operatorname{lcm}(x,y)$ 换成 $\frac{xy}{\gcd(x,y)}$。\
设 $dp_x=\sum_{i=1}^n\sum_{j=1}^mij[\gcd(i,j)=x]$，\
则问题的答案就是 $\sum_{i=1}^n\frac{dp_i}{i}$。\
直接求 $dp_x$ 不好求，我们考虑 $f_x=\sum_{i=1}^n\sum_{j=1}^mij[x\mid\gcd(i,j)]$，\
不难发现，$x\mid\gcd(i,j)$ 相当于 $x\mid i,x\mid j$, 那么就有\
$\begin{aligned}
f_x&=\sum_{x\mid i}^n\sum_{x\mid j}^mij\\
&=x^2\sum_{i=1}^{\lfloor\frac{n}{x}\rfloor}i\sum_{j=1}^{\lfloor\frac{m}{x}\rfloor}j \\
&=\frac{x^2\lfloor \frac{n}{x}\rfloor(\lfloor \frac{n}{x}\rfloor+1) \lfloor \frac{m}{x}\rfloor(\lfloor \frac{m}{x}\rfloor+1)}{4} 
\end{aligned}$\
观察发现，$f_x$ 相比 $dp_x$，多计算了 $dp_{2x},dp_{3x},......$，减去即可。\
于是 $dp_x=f_x-\sum_{x|i,x<i}^ndp_i$。\
调和级数证明时间复杂度是 $O(n\ln n)$ 的。\
核心代码：

```cpp
#define i1 __int128
#define ll long long
const int N=1e7+5,mod=20101009;
i1 dp[N];
int solve(int n,int m){
	if(n>m) swap(n,m);
	i1 ans=0;
	for(int i=n;i>=1;i--){
		int t1=n/i,t2=m/i;
		dp[i]=(i1)t1*(t1+1)*t2*(t2+1)/4*i*i;
		for(int j=i*2;j<=n;j+=i) dp[i]-=dp[j];
		ans+=dp[i]/i;
	}
	return (ans+mod)%mod;
}
```
最慢的点 1.61s
## 题外话
虽然这种方法思路简单，代码好写，但是单次的时间复杂度就是 $O(n\ln n)$ 的了，远远比不上其他单次 $O(n)$ 甚至 $O(\sqrt n)$ 的办法，也建议大家看完之后去学习一下正解，了解其他优秀的算法！
