题面太长了，给个 [传送门](https://www.luogu.com.cn/problem/P4922) 吧。

## 本题 $100$ 分做法

审题：只有当 boss 到达女武神当前那一格的时候，女武神才会攻击 boss，攻击完之后**女武神会后退一格**。也就是说女武神一共会攻击 $n$ 次。在后面做题中，请牢记这一点。

先对输入做一些手脚：看到 $atk\equiv 0\pmod {10}$，不妨将 $atk$ 除以十（**下文的 $atk$ 均为除以十后的 $atk$**），然后令题面中的 $(10x)\%atk$ 变为 $x$ 点伤害，则 $1$ 点伤害即为原来的 $atk$ 点伤害。boss 受到 $\lceil\dfrac{hp}{atk}\rceil$ 点伤害即死亡。

**下文的伤害均指如上处理过的伤害。**

不难发现，题目中的攻击：

1. 大招严格强于闪避：伤害高。

2. 技能严格强于爱酱的炸弹：伤害高，移速增加是对女武神来说的负面效果。

3. 大招严格强于奥托之光，因为**攻击完之后女武神会后退一格**，然后奥托之光清楚了燃烧 buff，那么暂停的 $10$ 秒根本没用。

4. 技能严格强于律者之力：有 buff，无移速增加。

5. 大招严格强于犹大的誓约：伤害高，暂停时间长，不减少 buff。

于是只有技能、分支攻击、大招是有用的。

技能和分支攻击会给 boss 带来燃烧 buff 或减速，所以可以推得大招最后放最好。

于是设 $dp_{i,j}$ 为放 $i$ 次技能，$j$ 次分支攻击带来的最大伤害。其中 $i+j\le n$。

$$
dp_{i,j}=\max\{dp_{i-1,j}+(i-1)(j+1)+8,dp_{i,j-1}+ij+7\}
$$

（若 $i,j$ 有负数则 $dp_{i,j}=0$）

在递推过程中统计“boss 死亡时距离资源最远的格子编号”或者“最大伤害值”。若放了 $i$ 次技能，$j$ 次分支攻击后，剩下放大招 $n-i-j$ 次，则伤害为 $dp_{i,j}+(n-i-j)(12+i(j+6))$，其中 $j+6$ 是因为分支攻击减缓了 $j$ 秒，大招减缓 $5$ 秒，boss 本身经过格子 $1$ 秒。若这个伤害能打死 boss，再计算最远在哪格击败 boss。

时间复杂度 $O(n^2)$。需要滚动数组优化至空间 $O(n)$。

**注意，输入的伤害是处理过的，输出记得还原！**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define N 10009
#define INF 0x3f3f3f3f
ull n,x,y,dp[2][N],ans,a,b,pos;
int main(){
	cin>>n>>x>>y;
	y/=10;pos=INF;
	a=0,b=1;
	for(ull i=0;i<=n;++i,a^=1,b^=1){
		for(ull j=0;j<=n;++j)
			if(i+j<=n){
				if(i)dp[a][j]=dp[b][j]+(i-1)*(j+1)+8;
				if(j)dp[a][j]=max(dp[a][j],dp[a][j-1]+i*j+7);
				ans=max(ans,dp[a][j]+(n-i-j)*(12+i*(j+6)));
				if(ans*y>=x)pos=min(pos,(x/y-dp[a][j]-1)/(12+i*(j+6))+1+i+j);
			}
	}
	if(pos==INF)printf("%llu\nMiHoYo Was Destroyed!\n",ans*y);
	else printf("%llu\nTech Otakus Save The World!\n",pos);
	return 0;
}
```

## 加强题 $100$ 分做法

[加强题传送门](https://www.luogu.com.cn/problem/U394776)

（如果链接失效或加强题目数据有误，请 at [zyn_](https://www.luogu.com.cn/user/710811)）

$$
\begin{aligned}
dp_{i,j}&=\max\{dp_{i-1,j}+(i-1)(j+1)+8,dp_{i,j-1}+ij+7\} \\
&=ij+7+\max\{dp_{i-1,j}+i-j,dp_{i,j-1}\}
\end{aligned}
$$

事实上，原题的 dp 转移方程，与 $n$，$hp$，$atk$ 均无关：所有的 $dp_{i,j}$ 不随输入变化而变化。

看起来很能优化的样子……

尝试输出一下每个 $dp_{i,j}$ 是从 $dp_{i-1,j}$ 还是 $dp_{i,j-1}$ 转移的（就是 $\max$ 取了哪一边）。$i,j$ 较小时，发现 $i\gt j$ 时从 $dp_{i-1,j}$ 转移，$i\le j$ 时从 $dp_{i,j-1}$ 转移。猜测 $i,j$ 较大时也是如此。

按照这个猜测，尝试计算 $dp_{i,j}$。

$$
dp_{i,j}=\begin{cases}
dp_{i-1,j}+i-j+ij+7,i\gt j \\
dp_{i,j-1}+ij+7,i\le j
\end{cases}
$$

那么：

$$
\begin{aligned}
dp_{i,i}&=dp_{i,i-1}+i^2+7 \\
&=(dp_{i-1,i-1}+1+i(i-1)+7)+i^2+7 \\
&=dp_{i-1,i-1}+2i^2-i+15 \\
&=\sum_{j=1}^{i}(2j^2-j+15) \\
&=\frac{4i^3+3i^2+89i}{6}
\end{aligned}
$$

设 $x,k$ 为自然数，

$$
\begin{aligned}
dp_{x,x+k}&=dp_{x,x}+\sum_{i=x+1}^{x+k}(ix+7) \\
&=dp_{x,x}+7k+\frac{xk(2x+k+1)}{2} \\
dp_{x+k,x}&=dp_{x,x}+\sum_{i=x+1}^{x+k}(i-x+ix+7) \\
&=dp_{x,x}+7k+\frac{xk(2x+k+1)+k(k+1)}{2}
\end{aligned}
$$

我们知道了所有的 $dp_{i,j}$ 的值，可以去验证猜测了。这个验证并不难，只需一个归纳即可，这里略去。

现在，固定 $n$ 的值，试着求出 $n=n_0$ 次攻击对 boss 造成的最大伤害。

设共放 $i$ 次技能，$j$ 次分支攻击后，连续放大招 $n-i-j$ 次，造成伤害为 $f_{i,j}$。则 $f_{i,j}=dp_{i,j}+(n-i-j)(12+i(j+6))$，在上文 $O(n^2)$ dp 的统计答案时已经提到过了。

$$
\begin{aligned}
f_{x,x+k}&=dp_{x,x+k}+(n-2x-k)(12+x(x+k+6)) \\
&=\frac{4x^3+3x^2+89x}{6}+7k+\frac{xk(2x+k+1)}{2}+(n-2x-k)(xk+x^2+6x+12) \\
f_{x+k,x}&=dp_{x+k,x}+(n-2x-k)(12+(x+k)(x+6)) \\
&=\frac{4x^3+3x^2+89x}{6}+7k+\frac{xk(2x+k+1)+k(k+1)}{2}+(n-2x-k)((x+6)k+x^2+6x+12)
\end{aligned}
$$

这是一个关于 $x,k$ 的函数。固定 $x$，则 $f_{x,x+k}$ 与 $f_{x+k,x}$ 都成为关于 $k$ 的二次函数，且二次项小于 $0$。可以证明，固定 $x$，将 $f_{x,y}$ 视为关于 $y$ 的函数时，它为**上凸函数**。

类似地，固定 $y$，将 $f_{x,y}$ 视为关于 $x$ 的函数时，它也为上凸函数。

于是，可以三分 $x$，再三分 $y$，求出最大的 $f_{x,y}$。这就是 $n_0$ 次攻击对 boss 造成的最大伤害。

但是我们可能还要求“boss 死亡时距离资源最远的格子编号”！

那就二分一下攻击次数 $n$，就做完了。

**以下代码可以通过加强版题目，但不能通过原题。**（为什么？请自己观察吧。）

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll __int128_t
inline ll read(){
	static char c=' ';
	static ll r=0;r=0;
	while(c<48||c>57)c=getchar();
	while(c>47&&c<58)r=r*10-48+c,c=getchar();
	return r;
}
void write(ll x){if(x>9)write(x/10);putchar(x%10+48);}
inline ll calc(ll n,ll x,ll y){
	static ll k;
	if(x<y){
		k=y-x;
		return x*(4*x*x+3*x+89)/6+7*k+(x*k*(2*x+k+1)>>1)+(n-2*x-k)*(12+x*(x+k+6));
	}
	k=x-y;
	return y*(4*y*y+3*y+89)/6+8*k+(y*k*(2*y+k+1)>>1)+(k*(k-1)>>1)+(n-2*y-k)*(12+(y+k)*(y+6));
}
ll getmax(ll n,ll x){
	static ll l,r,p,q,f,g,ans;
	if(n==x)return calc(n,x,0);
	l=0,r=n-x;ans=0;
	while(l<=r){
		p=(2*l+r)/3;ans=max(ans,f=calc(n,x,p));
		q=(l+2*r)/3;ans=max(ans,g=calc(n,x,q));
		if(f<g)l=p+1;
		else r=q-1;
	}
	ans=max(ans,calc(n,x,l));
	ans=max(ans,calc(n,x,l+1));
	return ans;
}
ll check(ll n){
	static ll l,r,p,q,f,g,ans;
	l=0,r=n;ans=0;
	while(l<=r){
		p=(2*l+r)/3;ans=max(ans,f=getmax(n,p));
		q=(l+2*r)/3;ans=max(ans,g=getmax(n,q));
		if(f<g)l=p+1;
		else r=q-1;
	}
	ans=max(ans,getmax(n,l));
	ans=max(ans,getmax(n,l+1));
	return ans;
}
ll t,n,a,b,l,r,mid;
int main(){
	t=read();
	while(t--){
		n=read();a=read();b=read();
		b/=10;a=(a-1)/b+1;
		l=1;r=n;
		while(l<=r){
			mid=(l+r)>>1;
			if(check(mid)>=a)r=mid-1;
			else l=mid+1;
		}
		if(l==n+1)write(check(n)*b),puts("\nMiHoYo Was Destroyed!");
		else write(l),puts("\nTech Otakus Save The World!");
	}
	return 0;
}
```
