[题目传送门](https://www.luogu.com.cn/problem/P10074)

## 前言

在一篇 20 年的校内训练的博客见到了这道题，只能说这题不是原创题了。

~~昨天模拟赛原封不动考了这 3 个题，但是我懒得抄。~~

然后因为我很菜，于是这篇题解写的颇为详细，也方便大家看懂。

感慨要熟练斜率优化还是得多做题。

## 正文

先从样例入手，样例引导我们有两种方法。一种就是死磕一个，另一种就是选定最小的那个 $a_i$，每一个都试一试这个值。**这是样例想告诉我们的**。但是不一定都是这样的，我们大可以选择中间的某个数 $a_i$，然后就以这个值来尝试。显然这种方法包含了上面的那两种方法。我们先将 $\{a_n\}$ 降序排序，假定选定的是第 $i$ 个数 $a_i$，那么最坏的情况就是前面的数都被尝试了一遍。所以就是 $\min\{a_i\times i\}$。

以上是 $m=1$ 的特殊情况，在我的那个题面是有这一档特殊性质的。下面对其拓展到 $m>1$ 的情况。

同样是先降序排序，然后~~艰难的~~发现我们在 $m=1$ 的性质可以套到这里。假定我们选择的 $m$ 个数的下标是 $\{pos_m\}$（默认 $pos_0=0$），那么就将其分成 $m$ 个区间，第 $i$ 个区间为 $(pos_{i-1},pos_i]$，然后这个东西就按上面 $m=1$  的情况搞。得到的答案就应该是

$${\rm ans}=\displaystyle\sum_{i=1}^m a_{pos_i}\times (pos_i-pos_{i-1})$$

于是就可以 dp 了。

```cpp
for(int i=1;i<=m;i++)
{
	for(int j=1;j<=n;j++)
	{
		for(int k=0;k<j;k++)
		{
			f[i][j]=min(f[i][j],f[i-1][k]+a[j]*(j-k));
		}
	}
}
for(int i=1;i<=n;i++)ans=min(ans,f[m][i]);
```

当然这东西可以被滚掉。

```cpp
for(int tim=1;tim<=n;tim++)
{
	for(int i=1;i<=n;i++)
		for(int j=0;j<i;j++)
			g[i]=min(g[i],f[j]+a[i]*(i-j));
	for(int i=0;i<=n;i++)f[i]=g[i];
}
```


视 $n,m$ 同阶，这个代码就是 $O(n^3)$ 的，理论上还不能通过，~~[实际却可以](https://www.luogu.com.cn/record/146871477)~~。

于是我们经过重重困难，~~尝试~~ 排除若干其他数据结构优化 dp 的方法，最终选定了斜率优化：

假设 $0\le j_1<j_2<i$，且 $j_1$ 优于 $j_2$，那么就有以下关系

$$f_{j_1}+a_i\times (i-j_1)<f_{j_2}+a_i\times (i-j_2)$$

进行整理可得

$$\dfrac{f_{j_1}-f_{j_2}}{j_1-j_2}>a_i$$

于是就是维护一个下凸壳了。

由于 $a_i$ 降序排序，而下凸壳的斜率 $k$ 却是升序，所以这里我们选用的是单调栈而不是单调队列。（因为不弹 head，只弹 tail，而且只取 tail）

时间复杂度就是喜闻乐见的 $O(n^2)$ 了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=2005;
ll inline read()
{
	ll num=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){num=(num<<3)+(num<<1)+(ch^48);ch=getchar();}
	return num*f;
}
int T;
ll n,m,a[N],f[N],g[N],ans;
int h,t,p,q[N];
double slope(int j1,int j2){return 1.0*(f[j1]-f[j2])/(j1-j2);}
void solve()
{
	n=read();m=read();ans=1e18;
	for(int i=1;i<=n;i++)a[i]=read();
	sort(a+1,a+1+n,greater<ll>());
	memset(f,0x3f,sizeof(f));f[0]=0;
	for(int tim=1;tim<=m;tim++)
	{
		memset(g,0x3f,sizeof(g));
		h=t=1;q[1]=0; // 所以 h 一点用没有
		for(int i=1;i<=n;i++)
		{
			while(h<t&&slope(q[t-1],q[t])>a[i])t--;
			g[i]=f[q[t]]+a[i]*(i-q[t]);
			while(h<t&&slope(q[t-1],q[t])>slope(q[t],i))t--;
			q[++t]=i;
		}
		for(int i=0;i<=n;i++)f[i]=g[i];
	}
	for(int i=1;i<=n;i++)ans=min(ans,f[i]);
	printf("%lld\n",ans);
}
int main(){
	T=1;while(T--)solve();
	return 0;
}
```
