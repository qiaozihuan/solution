另一种 $O(m\log n)$ 的可持久化左偏树做法。

考虑对于每个点，求出其到其子树每个点的距离，这个可以可持久化的大根左偏树维护，整个堆加某个值可以直接打标记。然后每加入一一个儿子，我们就把当前点堆顶和儿子的堆的堆顶组成的点对加入优先队列，即最长的两个端点分别在这两个部分里的路径，那么两个端点分别在这两个部分的其他路径明显要等到选完最长的路径才会被选，所以可以一边求答案一边加入新的路径。

我们每次从优先队列里取出一个点对 $(u,v)$，如果没有出现过就输出它的权值，下传 $u,v$ 的标记（这里要开新点），然后尝试加入 $(lson_u,v),(rson_u,v),(u,lson_v)(u,rson_v)$，即加入比 $(u,v)$ 小的路径，然后就做完了。复杂度是 $O(m\log n)$。

::::success[代码]
```
//Just Sayori
#pragma GCC diagnostic ignored "-Wnarrowing"
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <bitset>
#include <vector>
#include <random>
#include <queue>
#include <map>
#define ll long long
#define ull unsigned long long
#define rnt register int
#define gr getchar
#define pr putchar
#define N 500005
#define M 1000000007
//#define M 998244353
#define for1(i,a,b) for (rnt i=(a);i<=(b);i++)
#define for2(i,a,b) for (rnt i=(a);i>=(b);i--)
using namespace std;
inline ll read()
{
	ll x=0,f=1;
	char ch=gr();
	while (ch<'0' || ch>'9') ch=='-'?f=-1,ch=gr():ch=gr();
	while (ch>='0' && ch<='9') x=(x<<3)+(x<<1)+(ch^48),ch=gr();
	return x*f;
}
inline int add(int a,int b,int mod){return (a+=b)>=mod?a-=mod:a;}
inline int del(int a,int b,int mod){return (a-=b)<0?a+=mod:a;}
template<typename T> inline bool chkmax(T &x,T y){return (x<y)?x=y,1:0;}
template<typename T> inline bool chkmin(T &x,T y){return (x>y)?x=y,1:0;}
struct edge
{
	int v,w,next;
}e[N<<1];
int head[N],cnt;
inline void tdd(int u,int v,int w)
{
	e[++cnt]={v,w,head[u]},head[u]=cnt;
	e[++cnt]={u,w,head[v]},head[v]=cnt;
}
int tot;
int rt[N];
bool vis[N];
struct node2
{
	int u,w;
	bool operator <(node2 o)const
	{
		return w<o.w;
	}
};
struct node3
{
	int u,v,w;
	bool operator <(node3 o)const
	{
		return w<o.w;
	}
};
map<pair<int,int>,bool> mp;
priority_queue<node2> q;
priority_queue<node3> q2;
#define lc(x) s[x].lc
#define rc(x) s[x].rc
#define d(x) s[x].d
#define w(x) s[x].w
#define tg(x) s[x].tg
struct node
{
	int lc,rc,d,w,tg;
}s[N<<5];
inline void push_down(int u)
{
	if (!tg(u)) return;
	if (lc(u)) s[++tot]=s[lc(u)],lc(u)=tot,w(lc(u))+=tg(u),tg(lc(u))+=tg(u);
	if (rc(u)) s[++tot]=s[rc(u)],rc(u)=tot,w(rc(u))+=tg(u),tg(rc(u))+=tg(u);
	tg(u)=0;
}
int merge(int u,int v,int x=0)
{
	if (!u || !v) return u|v;
	if (w(u)<w(v)) swap(u,v);
	push_down(u),s[x=++tot]=s[u],rc(x)=merge(rc(u),v);
	if (d(lc(x))<d(rc(x))) swap(lc(x),rc(x));
	return d(x)=d(rc(x))+1,x;
}
void dfs(int u,int f)
{
	rt[u]=++tot;
	for (rnt i=head[u];i;i=e[i].next)
	{
		int v=e[i].v;
		if (v==f) continue;
		dfs(v,u),s[++tot]=s[rt[v]];
		w(tot)+=e[i].w,tg(tot)+=e[i].w;
		q2.emplace(node3{tot,rt[u],w(tot)+w(rt[u])});
		rt[u]=merge(rt[u],tot);
	}
}
int main()
{
	int n=read(),m=read(),u,v,w;
	for1 (i,1,n-1) u=read(),v=read(),w=read(),tdd(u,v,w);
	dfs(1,0);
	while (m)
	{
		u=q2.top().u,v=q2.top().v,w=q2.top().w,q2.pop();
		if (mp.find(make_pair(u,v))!=mp.end()) continue;
		mp[make_pair(u,v)]=1,m--,cout<<w<<"\n";
		push_down(u),push_down(v);
		if (lc(u)) q2.emplace(node3{lc(u),v,w(lc(u))+w(v)});
		if (rc(u)) q2.emplace(node3{rc(u),v,w(rc(u))+w(v)});
		if (lc(v)) q2.emplace(node3{u,lc(v),w(u)+w(lc(v))});
		if (rc(v)) q2.emplace(node3{u,rc(v),w(u)+w(rc(v))});
	}
	return 0;
}
/*
STO zyn0309 OTZ
*/
```
