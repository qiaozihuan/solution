我的评价：李超树优化DP板子题

## $70$ 分

设 $dp_i$ 表示从 $1$ 号点到 $i$ 号点的最大 $\mathrm{RP}$。

转移：
$$
dp[i]=\max_{1\le j <i }\frac{dp[j]}{2}-F_j+T_iT_j
$$
时间复杂度：$O(n^2)$。

实现较简单，不给出。

## $100$ 分

使用李超树优化DP

广告：[李超线段树详解](https://www.luogu.com.cn/article/imtno8p4)

设 $k_i=T_j$，$b_i=dp[i]/2-F_i$（这里 $k_i$ 表示斜率，$b_i$ 表示 $y$ 轴截距）

遍历时的横坐标也就是 $T_i$。

时间复杂度：$O(n\log_2n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e5+5;
const int M=5e5+5;
ll n,f[N],t[N],dp[N],k[N],b[N];
int s[M<<2],u;
inline ll g(int x,int id)
{
	return k[id]*x+b[id];
}
void update(int x,int l,int r,int t)//修改
{
	if(l==r)
	{
		if(g(l,t)>g(l,s[x]))s[x]=t;
		return;
	}
	int m=(l+r)>>1;
	if(g(m,t)>g(m,s[x]))swap(t,s[x]);
	if(g(l,t)>g(l,s[x]))
	{
		update(x<<1,l,m,t);
	}
	else if(g(r,t)>g(r,s[x]))
	{
		update(x<<1|1,m+1,r,t);
	}
}
ll query(int x,int l,int r)//查询
{
	if(l==r)return g(u,s[x]);
	int m=(l+r)>>1;
	return max(g(u,s[x]),u<=m?query(x<<1,l,m):query(x<<1|1,m+1,r));
}
int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&t[i]);
	}
	for(int i=1;i<=n;i++)
	{
		scanf("%d",&f[i]);
	}
	b[0]=-1e18;
	k[1]=t[1],b[1]=-f[1];//dp[1]=0的初始化
	update(1,0,M,1);
	long long ans=0;
	for(int i=2;i<=n;i++)
	{
		u=t[i];
		dp[i]=query(1,0,M);
		if(ans<dp[i])ans=dp[i];//别忘了取最大值！！！题目是在你选择的岛屿停下
		k[i]=t[i];
		b[i]=dp[i]/2-f[i];
		update(1,0,M,i);
	}
	cout<<ans;
	return 0;
}
```
