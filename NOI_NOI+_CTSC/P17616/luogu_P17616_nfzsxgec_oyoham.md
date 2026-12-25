### problem
给出 $ (\mathbb{Z}_n)^2 $ 上的离散**环面**，以及直线 $y\equiv kx \pmod n$（显然直线上有 $n$ 个整点），询问环面内不包含任何点的矩形面积最大值（可以在边界上）。
### solution
下面的点 $(x,y)$ 均表示离散环面 $ (\mathbb{Z}_n)^2 $ 上的点 $(x\bmod n,y\bmod n)$
#### 60pts
考虑答案矩形的边界，每个边界上至少有一个点（不然一定可以继续扩大），不是一般性的令答案矩形左边界上有点 $(0,0)$。

此时我们考虑枚举矩形的右边界，不难发现固定右边界在直线 $x=r$ 后，我们可以求出最优上边界 $U_r=\min\limits_{0<i<r}(ip \bmod n)$ 和最优下边界 $D_r=\max\limits_{0<i<r}(ip \bmod n)$。不难发现该矩形穿过了环面的下边界（即直线 $y=0$），因此面积应为 $r\times(U_r+n-D_r)$，枚举 $r$ 可以前缀优化快速计算，最后取 $\max$，时间复杂度为 $O(Tn)$。

#### 100pts
考虑去掉无用点。

如果 $x=r$ 上的点 $(r,pr)$ 不满足 $(pr\bmod n) < U_r$ 或 $(pr\bmod n) > D_r$，即 $pr \bmod n$ 不能作为前缀的极值，则该点上的答案一定不为最优答案。  

考虑哪些点能作为前缀极值点。$x=1$ 时前缀极值点只有 $(1,p)$。

往后考虑此时的上极值点 $(a,pa)$ 和下极值点 $(b,pb)$。考虑 $a+b$ 处的位置：

分情况考虑点 $(a+b,p(a+b))$：

- $(pa\bmod n)+(pb \bmod n)<n$，此时显然有 $(p(a+b)\bmod n))=(pa\bmod n)+(pb \bmod n)>(pa\bmod n)$，则 $(a+b,p(a+b))$ 将会成为新的上极值点。
- $(pa\bmod n)+(pb \bmod n)\ge n$，此时显然有 $(p(a+b)\bmod n)=(pa\bmod n)+(pb \bmod n)-n<(pb\bmod n)$，则 $(a+b,p(a+b))$ 将会成为新的下极值点。

或者更直接的，可以记 $f_a=n-(pa\bmod n),g_b=(pb\bmod n)$ 则 $f_a>g_b$ 时 $f_{a+b}=f_a-g_b$，$f_a<g_b$ 时 $g_{a+b}=g_{b}-f_{a}$。

因此我们可以维护当前的两个极值点 $a,b$ 然后新到一个极值点 $a+b$ 时的答案为 $(a+b)(f_a+g_b)$。

考虑只记 $f,g$，这个过程很像更相减损术，考虑将其优化到时间复杂度正确的辗转相减法。

因此我们需要批量处理中间的一系列操作，不失一般性的假设当前信息为 $f,g,a,b$ 且 $f>g$（显然，相对应的有 $a<b$），初始为 $n,p,0,1$。

假设计算当前的 $f$ 减去了 $c$ 个 $g$ 的答案，不难发现答案应为 $((a+cb)+b)\times((f-cg)+g)$ 展开得 $(-bg)c^2+(bf-ag)c+(a+b)(f+g)$，解方程，得最大值的 $c$ 为 $c_R=\frac{bf-ag}{2bg}$（这部分不会的可以学习一下初三一元二次方程的知识，函数 $ax^2+bx+c$ 的极值点为 $x=-\frac{b}{2a}$）。

不难发现因为 $b>a,f>g$ 所以 $bf>ag$ 因此 $c_R>0$。

实际我们的 $c$ 只能取整数，因此最优只能取 $[c_R]$，其中 $[x]$ 表示 $x$ 四舍五入到整数的值。

还有因为我们的 $c$ 要满足 $f-cg$ 非负，因此最后能取到的 $c=\min(\left[\frac{bf-ag}{2bg}\right],\left\lfloor\frac{f}{g}\right\rfloor)$。

这样我们就能通过这道题了，时间复杂度 $O(T\log n)$。

当然，你要写二分也不是不行，时间复杂度还是 $O(T\log n)$，但是不够帅。

对了，注意到最大答案是 O(n^2) 量级的，注意开 `__int128`。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll __int128
#define int ll
inline ll read(){
	ll x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48){
		if(c==45) f=-1;
		c=getchar();
	}
	while(c<58&&c>47){
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(ll x){
	if(x<0ll) putchar(45),x=~x+1;
	if(x>9ll) write(x/10);
	putchar(x%10|48);
}
int T=read();
signed main(){
	while(T--){
		int n=read(),q=read();
		int A=n,B=q,a=0,b=1,ans=0;//A,B 是题解中的 f,g
		while(B){
			auto f=[&](int x){return (a+b+b*x)*(A-B*x+B);};
			int c=A/B,rc=(A*b-a*B+b*B)/(2*B*b);//分子 +bB（整体+1/2） 后向下取整即为四舍五入
			rc=min(rc,c);//限制有边界
			ans=max(f(rc),ans);
      //辗转相除后交换，保证 b>a A>B。
			A-=B*c;
			a+=b*c;
			swap(A,B);
			swap(a,b);
		}
		write(ans);putchar(10);
	}
}
```
::::
