### 前言
树剖学了人要傻掉的，想不到别的思路了。
### 题意
求树上两点间路径上的点的点权的不同的质因数个数。
### 思路
那显然树剖啊。  
线段树每个点都是一个 bitset ，$100000$ 以内有 $9592$ 个质数，bitset 开 $10000$ 就可以了。线段树维护区间 bitor 和，不需要修改。  
时间复杂度 $\Theta(\frac{mn\log^2n}{\omega})$，其中 $m$ 表示点权值域中的质数个数。
### 实现
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=50010,M=100010,B=10010;
ll n,m,dfn,cnt;
ll Dep[N],Fa[N],hSon[N],Size[N],Dfn[N],Rank[N],Top[N];
bitset<B>Val[N],T[N<<2];
vector<ll>G[N];
//树剖板子
void dfs1(ll x,ll f)
{
	Dep[x]=Dep[f]+1;
	Fa[x]=f;
	hSon[x]=-1;
	Size[x]=1;
	for(ll y:G[x])
	{
		if(y==f)continue;
		dfs1(y,x);
		Size[x]+=Size[y];
		if(hSon[x]==-1||Size[y]>Size[hSon[x]])
			hSon[x]=y;
	}
}
void dfs2(ll x,ll f)
{
	Top[x]=f;
	Dfn[x]=++dfn;
	Rank[dfn]=x;
	if(hSon[x]==-1)return;
	dfs2(hSon[x],f);
	for(ll y:G[x])
	{
		if(y==hSon[x]||y==Fa[x])continue;
		dfs2(y,y);
	}
}
//线段树板子
inline ll ls(ll p)
{
	return p<<1;
}
inline ll rs(ll p)
{
	return p<<1|1;
}
inline void pushup(ll p)
{
	T[p]=T[ls(p)]|T[rs(p)];
//维护 bitor 和
}
void build(ll p,ll pl,ll pr)
{
	if(pl==pr)
	{
		T[p]=Val[Rank[pl]];
		return;
	}
	ll mid=(pl+pr)>>1;
	build(ls(p),pl,mid);
	build(rs(p),mid+1,pr);
	pushup(p);
}
bitset<B>query(ll L,ll R,ll p,ll pl,ll pr)
{
	if(L<=pl&&pr<=R)return T[p];
	bitset<B>res;
	res.reset();
	ll mid=(pl+pr)>>1;
	if(L<=mid)res|=query(L,R,ls(p),pl,mid);
	if(R>mid)res|=query(L,R,rs(p),mid+1,pr);
	return res;
}
ll query(ll x,ll y)
{
	bitset<B>res=0;
	while(Top[x]!=Top[y])
	{
		if(Dep[Top[x]]<Dep[Top[y]])swap(x,y);
		res|=query(Dfn[Top[x]],Dfn[x],1,1,n);
		x=Fa[Top[x]];
	}
	if(Dep[x]>Dep[y])swap(x,y);
	res|=query(Dfn[x],Dfn[y],1,1,n);
	return res.count();
}
bitset<M>P;
ll Prm[B];
void seive(ll n)
//埃氏筛
{
	P.set();
	P[0]=P[1]=0;
	for(int i=2;i<=sqrt(n);i++)
		if(P[i])
			for(int j=i;j<=n/i;j++)
				P[i*j]=0;
	for(int i=2;i<=n;i++)
		if(P[i])
			Prm[++cnt]=i;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	seive(100000);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
	{
		ll x;
		cin>>x;
		for(int j=1;j<=cnt;j++)
			if(x%Prm[j]==0)
				Val[i][j]=1;
	}
	for(int i=1;i<=n-1;i++)
	{
		ll x,y;
		cin>>x>>y;
		G[x].push_back(y);
		G[y].push_back(x);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	while(m--)
	{
		ll x,y;
		cin>>x>>y;
		cout<<query(x,y)<<'\n';
	}
}
```
