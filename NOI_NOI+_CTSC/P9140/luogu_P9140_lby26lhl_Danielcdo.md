### 前言
挺有意思的一道题，颠覆了我对同余最短路的固化认知。由于作者是一个蒟蒻，所以选择介绍一种朴素但好理解的方法。

### 初步转化
题意是背包，但是容量极大。由于答案随着容量的增大主要呈上升趋势，难以直接计算，所以考虑反过来算。先考虑答案上限，理想状态显然是物品可以分割，那么就变成了贪心，找到性价比最大的物品，设体积为 $m$，价值为 $p$。因此答案上界可表示为 $\frac{V}{m}\times p$。用序列 $x$ 表示实际方案每种物品选择数量，因此 $V$ 可表示为 $\sum x_iv_i$，实际价值 $C$ 可表示为 $\sum x_ic_i$。

要使 $C$ 最大，即使 $C$ 与答案上界之差最小。化简后差值可表示为：$drt=\sum x_i(v_ip-c_im)$。设代价 $w_i=v_ip-c_im$，则问题变成体积和确定的情况下求代价最小，根据定义容易发现 $w_i\ge 0$。

### 暴力计算
接下来的部分先考虑 DP，设 $f_x$ 表示体积和为 $i$ 时的最小代价，转移为 $f_x=\min (f_{x-v_i}+w_i)$。但是背包太大，且转移简单，考虑转到图上解决， $0$ 到 $V$ 共 $V+1$ 个点，每个点有 $n$ 条出边，分别代表一种物品，边权为 $w_i$，每次询问求 $0$ 到 $V$ 的最短路径。

### 尝试贪心

直接建图仍然无法解决，尝试贪心。因为选性价比最大的物品代价为 $0$，且背包容量太大，所以最优解一定选了大量这种物品。设：

$g_y=\min_{i \equiv y \pmod m} f_i$

这样就可以跑同余最短路了，大幅度减少了点的数量和边的数量，能在 $O(nm \log (nm))$ 的时间复杂度内算出 $g$ 数组。答案与上界最小差值（也就是最短路长度）就能表示为 $res(V)=g_{V\bmod m}$，因为最大化了选性价比最高的物品数量。然后把 $res$ 带入求得实际答案，这样问题就解决了？

### 结论证明
喜欢刨根问底的同学会疑惑，为什么 $res(V)=g_{V\bmod m}$？由于实际：

$res(V)=\min_{i \equiv V \pmod m \space and \space i\le V} f_i$

这与 $g$ 的定义非常相似，唯一的不同点在于这里要求 $i\le V$。那么要证明这两个值相等只需证 $g_y$ 取到最小值时满足 $i\le V$ 即可。即在模 $m$ 意义下的一个同余类：$x,x+m,x+2m,\dots$ 中取一个体积和，路径代价和取最小时一定满足体积和 $\le V$。为什么呢？

考虑一条路径什么时候才会代价最小。如果经过了两个点 $x$ 和 $y$ 满足 $x \equiv y \pmod m$，那么一定不优，因为 $x$ 和 $y$ 之间的一段路可以用选性价比最高的物品来替换，代价为 $0$。换而言之，一个路径代价最小一定不会穿过一个同余类两次。那么，由于同余类个数只有 $m$ 个，所以最优解路径一定最多经过 $m$ 个点。每走一条边带来体积 $10^5$，所以总体积 $10^5\times 10^5=10^{10}\le V$。得证。

### 代码
```cpp
#include <iostream>
#include <cstdio>
#include <queue>
#define int long long
using namespace std;
int read()
{
	char c=getchar();
	int f=1,x=0;
	while(c<'0'||c>'9')
	{
		if(c=='-') f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')
	{
		x=(x<<1)+(x<<3)+(c^'0');
		c=getchar();
	}
	return x*f;
}
void print(int x)
{
	if(x<0)
	{
		putchar('-');
		x=-x;
	}
	if(x>9) print(x/10);
	putchar(x%10+'0');
}
const int N=55,M=1e5+5,inf=1e18;
int n,m,q,a[N],b[N],f[M];
void dij()
{
	for(int i=1;i<m;i++) f[i]=inf;
	priority_queue<pair<int,int>> q;
	q.push(make_pair(0,0));
	while(q.size())
	{
		int u=q.top().second;
		q.pop();
		for(int i=2;i<=n;i++)
		{
			int v=(u+a[i])%m;
			int w=a[i]*b[1]-a[1]*b[i];
			if(f[u]+w<f[v]) f[v]=f[u]+w,q.push(make_pair(-f[v],v));
		}
	}
}
signed main()
{
	n=read();
	q=read();
	for(int i=1;i<=n;i++)
	{
		a[i]=read();
		b[i]=read();
		if(i>1&&1ll*b[i]*a[1]>1ll*b[1]*a[i]) swap(a[1],a[i]),swap(b[1],b[i]);
	}
	m=a[1];
	dij();
	while(q--)
	{
		int x=read();
		if(f[x%m]==inf) puts("-1");
		else print((x*b[1]-f[x%m])/a[1]),putchar('\n');
	}
	return 0;
}
```
