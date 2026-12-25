这是一道斜率优化 DP。

首先简化弦图。只有从该弦的上端点左边到下端点右边穿过，该弦才会消失。考虑到每条弦都必须删掉，对于两条弦的位置，分为 $3$ 种特殊情况：

1. 共上端点。显然，下端点最靠右的弦被消掉时，靠左的弦也一定会被消掉。因此不用再考虑靠左的弦。

2. 共下端点。上端点靠左的弦被消掉时，靠右的边也一定会被消掉。因此不用再考虑靠右的弦。

3. 中间部分相交。可以发现：一定有一条弦上端点在另一条弦上端点的左端，且这条弦下端点在另一条弦下端点的右端。只要这条弦被消掉，另一条弦也一定会被消掉，不用考虑。

将不用考虑的弦全都删去，剩下的弦完全互不相交。消去剩下的弦并对其排序，于是考虑 DP。设 $dp_{i}$ 表示消去前 $i$ 条弦所需的代价。设上端点的前缀最小值为 $pre_{i}$，下端点的后缀最小值为 $bre_{i}$，易得：
$$dp_{i}=\min_{0\leqslant j<i}{(dp_{j}+pre_{(u_{(i+1)}-1)}\cdot bre_{(v_{i}+1)})}$$ 

其中，下标 $0$ 是一个初始化。

推导：

设 $mina_{i}$、$minb_{i}$ 分别为 $pre_{(i-1)}$ 与 $bre_{(i+1)}$。令 $j_{1}<j_{2}$ 且 $j_{1}$ 更优。
$$dp_{j_{1}}+mina_{u_{(j_{1}+1)}}\cdot minb_{v_{i}}<dp_{j_{2}}+mina_{u_{(j_{2}+1)}}\cdot minb_{v_{i}}$$ 

$mina$ 单调不增，需变号：
$$\frac{dp_{j_{1}}-dp_{j_{2}}}{mina_{u_{(j_{2}+1)}}-mina_{u_{(j_{1}+1)}}}>minb_{v_{i}}$$ 

然后正常维护凸包。


---

代码：


---


```cpp
#include<bits/stdc++.h>
using namespace std;
const int range=1e6+5;
const double lim=1e18;
int n,m;
long long a[range],b[range];
struct line
{
	int u,v;
	bool operator <(const line &o) const
	{
		if(u==o.u) return v>o.v;
		return u<o.u;
	}
}line[range];
int len,u[range],v[range];
long long mina[range],minb[range];
int que[range];
long long dp[range];
inline double slope(int j1,int j2)
{
	if(mina[u[j1+1]]==mina[u[j2+1]]) return lim;
	return 1.0*(dp[j1]-dp[j2])/(mina[u[j2+1]]-mina[u[j1+1]]);
}
int main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	for(int i=1;i<=n;i++) scanf("%lld",&b[i]);
	for(int i=1;i<=m;i++) scanf("%d%d",&line[i].u,&line[i].v);
	sort(line+1,line+1+m);
	int rec=0;
	for(int i=1;i<=m;i++)
	{
		if(line[i].u==line[i-1].u) continue;
		if(line[i].v>rec)
		{
			u[++len]=line[i].u;
			v[len]=line[i].v;
			rec=line[i].v;
		}
	}
	//cout << "ok" << endl;
	mina[1]=a[1],minb[n]=b[n];
	for(int i=2;i<=n;i++) mina[i]=min(mina[i-1],a[i]);
	for(int i=n;i>=2;i--) mina[i]=mina[i-1];
	for(int i=n-1;i;i--) minb[i]=min(minb[i+1],b[i]);
	for(int i=1;i<n;i++) minb[i]=minb[i+1];
	int l,r;
	l=r=1;
	for(int i=1;i<=len;i++)
	{
		while(l<r && slope(que[l],que[l+1])<=minb[v[i]]) l++;
		dp[i]=dp[que[l]]+mina[u[que[l]+1]]*minb[v[i]];
		while(l<r && slope(que[r-1],que[r])>=slope(que[r],i)) r--;
		que[++r]=i;
	}
	printf("%lld",dp[len]);
	return 0;
}
```
