# [P6961](https://www.luogu.com.cn/problem/P6961)
## Step1 暴力枚举
直接求出每条路径第 $k$ 大边是比较麻烦的，所以可以假设其中一条边是第 $k$ 大边，边权为 $w$，那么可以先将边权小于 $w$ 的变成 $0$，边权大于等于 $w$ 的减小 $w$，即将边权为 $t$ 变为 $\max(0,t-w)$，然后求出 $1$ 与 $n$ 的最短路，而 $a=dis_n+k \times w$。最后枚举每一条边下的 $a$,答案为 $\min(a)$。

这样做可能会有以下 $3$ 种情况。

- $w$ 恰好为此时最短路上的第 $k$ 大边边权,无影响。
- $w$ 比此时最短路上的第 $k$ 大边边权小，这样会使本该变成 $0$ 的边未变成 $0$，答案会偏大。
- $w$ 比此时最短路上的第 $k$ 大边边权大，这样会使本来边权小于 $w$ 的边的贡献变成 $w$。

因此，$a$ 一定不小于真实答案，且在 $\min(a)$ 一定是真实答案。

代码如下。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int _=3003;
int n,m,l,u,v;
ll W,w,dis[_],ans;
set<ll>s;
struct edge
{	int v;
	ll w;
	bool operator<(const edge &o)const{	return w>o.w;}
}	;
vector<edge>e[_];
priority_queue<edge>q;
inline void dij(ll x)
{	for(int i=2;i<=n;i++)	dis[i]=1e18;
	q.push({1,dis[1]=0});
	while(!q.empty())
	{	u=q.top().v,w=q.top().w,q.pop();
		if(dis[u]!=w)	continue;
		for(auto t:e[u])	if(dis[t.v]>w+(W=max(0ll,t.w-x)))	q.push({t.v,dis[t.v]=w+W});
	}
}
signed main()
{	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>l;
	for(int i=1;i<=m;i++)	cin>>u>>v>>w,e[u].push_back({v,w}),e[v].push_back({u,w}),s.insert(w);
	dij(0),ans=dis[n];
	for(auto w:s)	dij(w),ans=min(ans,dis[n]+l*w);
	cout<<ans;
	return 0;
}
```
时间复杂度为 $O(m^2\log m)$。
## Step2 二分
对于求值函数而言，仔细观察后会发现这类似于开口向上的二次函数，而答案便是其最小值值。因此我们可以用类似二分的方法求出最小值。

**但是**函数中存在一些平台，会使得二分的过程中值域错误偏移。那只好想左右段分治计算。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int _=3003;
int n,m,l,u,v,sl,L,R,M;
ll W,w,dis[_],ans,s[_],a,b,c,A[_];
struct edge
{	int v;
	ll w;
	bool operator<(const edge &o)const{	return w>o.w;}
}	;
vector<edge>e[_];
priority_queue<edge>q;
inline ll dij(int p)
{	ll x=s[p];
	if(A[p])	return A[p];
	for(int i=1;i<=n;i++)	dis[i]=1e18;
	q.push({1,dis[1]=0});
	while(!q.empty())
	{	u=q.top().v,w=q.top().w,q.pop();
		if(dis[u]!=w)	continue;
		for(auto t:e[u])	if(dis[t.v]>w+(W=max(0ll,t.w-x)))	q.push({t.v,dis[t.v]=w+W});
	}
	return A[p]=dis[n]+l*x;
}
inline ll G(int L,int R)
{	if(R<L)	return 1e18;
	ll a,b,c,ans=1e18;
	while(L<=R)
	{	M=(L+R)>>1,a=dij(M-1),b=dij(M),c=dij(M+1),ans=min({ans,b,c,a});
		if(a>b&&b<c)	return ans;
		if(a==b&&b==c)	return min({ans,G(L,M-1),G(M+1,R)});
		if(a<=b&&b<=c)	R=M-1;
		else	L=M+1;
	}
	return ans;
}
signed main()
{	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>l;
	for(int i=1;i<=m;i++)	cin>>u>>v>>w,e[u].push_back({v,w}),e[v].push_back({u,w}),s[i]=w;
	sort(s+1,s+m+1),sl=unique(s+1,s+m+1)-s-1,ans=dij(0),L=1,R=sl,s[0]=s[sl+1]=1e9+9;
	cout<<min(ans,G(1,sl));
	return 0;
}
```
此时，再加上记忆化后时间复杂度最坏情况下会达到 $O(m^2 \log m)$，而最优情况下只有 $O(m \log^2 m)$。

此处感谢讨论区的大佬指出问题。
## 后记
校内模拟赛时做到了这题，时间限制是 $1$ 秒。结果 std 是用 $O(m^2\log m)$ 的做法做的。导致写正解的值得了 $10$ 分，写部分分的拿了 $30$ 分。
