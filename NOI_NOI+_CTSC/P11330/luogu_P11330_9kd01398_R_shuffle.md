我们不妨考虑暴力怎么做，即我们对于一棵边权可修改树，有若干个可以变动的关键点，给出一个点，问距离这个点最近的关键点的距离是多少。考虑朴素做法，我们可以枚举这个点的祖先，然后在最开始遍历整棵树的时候就存每个点的儿子中的关键点的深度，然后把这个点个消掉之后求每个祖先深度最浅的儿子即可。

那么显然暴力的话修改和询问都应该是 $O(n)$ 的复杂度，我们不能接受，考虑其他思路。实际上，我们在往上暴力跳的时候，这样会导致一条边被重复经过很多次，所以考虑减少这个次数，所以不难想到用树链剖分来维护这个过程。

考虑我们在重链上维护什么信息。显然，我们一定会维护一条重链上的点的深度与深度的最小值，这样就能快速更新最小值信息；但是只维护这个显然是少了，再考虑维护一个点的子树内的关键点的深度最小值和自己深度的二倍的差，树上差分可以知道，对于任意一个点，只要确定了一个点作为一条路径两个端点的最近公共祖先，维护了上面的信息就可以确定这个点上的答案了。但是我们发现实际上这样维护会导致我们必须修改一段连续的链的答案，这样问题就又退化成 $O(n)$ 的了，所以考虑借鉴动态 dp，只维护轻儿子的信息，这样就可以只在跳到轻边修改，直接变成 $O(\log n)$ 的了。

那么考虑每种修改怎么做，首先是加入或删除一个关键点，我们直接在深度的信息上加入或删除这个点的信息，具体可以考虑把值变为真实值或极大值。修改边权直接在子树上修改，然后再向上跳重链修改。但是问题就在于深度的真实值，实际上我们可以再开一个线段树维护，这是好做的。时间复杂度 $O(n\log^2n)$，是树剖的正常复杂度。

```cpp
/*胡金梁*/
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
	int f=1,re=0;
	char ch=getchar();
	while(!isdigit(ch)){ if(ch=='-') f=-1; ch=getchar();}
	while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^'0'),ch=getchar();
	return re*f;
}
const int N=1e5+5;
const long long inf=1e17;
int n,q;
long long dis[N];
int top[N],dfn[N],tot,sze[N],f[N],son[N],fe[N],sum,rev[N];
vector<pair<int,int> >gra[N];
bool fg[N];
struct sgt
{

long long t[N<<2],tag[N<<2];
void build(int num,int l,int r)
{
	if(l==r)
	{
		t[num]=dis[rev[l]];
		return ;
	}
	int mid=(l+r)>>1;
	build(num*2,l,mid);
	build(num*2+1,mid+1,r);
}
void modify(int num,int l,int r,int pl,int pr,int x)
{
	if(l>=pl&&r<=pr)
	{
		tag[num]+=x;
		return ;
	}
	int mid=(l+r)>>1;
	if(pl<=mid) modify(num*2,l,mid,pl,pr,x);
	if(pr>mid) modify(num*2+1,mid+1,r,pl,pr,x);
}
long long query(int num,int l,int r,int pos)
{
	if(l==r) return t[num]+tag[num];
	int mid=(l+r)>>1;
	if(pos<=mid) return query(num*2,l,mid,pos)+tag[num];
	else return query(num*2+1,mid+1,r,pos)+tag[num];
}

}T;
struct SGT
{

long long minn[N<<2],tag[N<<2];
SGT()
{
	for(int i=0;i<(N<<2);i++) minn[i]=inf;
}
void push_up(int num)
{
	minn[num]=min(minn[num*2],minn[num*2+1]);
}
void push_down(int num)
{
	minn[num*2]+=tag[num];
	minn[num*2+1]+=tag[num];
	tag[num*2]+=tag[num];
	tag[num*2+1]+=tag[num];
	tag[num]=0; 
}
void modify(int num,int l,int r,int pl,int pr,long long x)
{
	if(l>=pl&&r<=pr)
	{
		minn[num]+=x;
		tag[num]+=x;
		return ;
	}
	push_down(num);
	int mid=(l+r)>>1;
	if(pl<=mid) modify(num*2,l,mid,pl,pr,x);
	if(pr>mid) modify(num*2+1,mid+1,r,pl,pr,x);
	push_up(num);
}
void modify_val(int num,int l,int r,int pos,long long x)
{
	if(l==r)
	{
		minn[num]=x;
		return ;
	}
	push_down(num);
	int mid=(l+r)>>1;
	if(pos<=mid) modify_val(num*2,l,mid,pos,x);
	else modify_val(num*2+1,mid+1,r,pos,x);
	push_up(num);
}
long long query(int num,int l,int r,int pl,int pr)
{
	if(l>=pl&&r<=pr) return minn[num];
	push_down(num);
	int mid=(l+r)>>1;
	long long re=inf;
	if(pl<=mid) re=min(re,query(num*2,l,mid,pl,pr));
	if(pr>mid) re=min(re,query(num*2+1,mid+1,r,pl,pr));
	return re;
}

}t1,t2;
void dfs(int u,int fa)
{
	f[u]=fa;
	sze[u]=1;
	for(auto x:gra[u])
	{
		int v=x.first,w=x.second;
		if(v==fa) continue;
		dis[v]=dis[u]+w;
		fe[v]=w;
		dfs(v,u);
		sze[u]+=sze[v];
		if(sze[v]>sze[son[u]]) son[u]=v;
	}
}
void dfs2(int u,int tp)
{
	top[u]=tp;
	rev[dfn[u]=++tot]=u;
	if(!son[u]) return ;
	dfs2(son[u],tp);
	for(auto x:gra[u])
	{
		int v=x.first;
		if(v==f[u]||v==son[u]) continue;
		dfs2(v,v);
	}
}
long long ask(int u)
{
	if(!sum) return -1;
	long long re=inf;
	int ts=u;
	while(u)
	{
		re=min(re,t2.query(1,1,n,dfn[top[u]],dfn[u]));
		if(fg[u]) re=min(re,-T.query(1,1,n,dfn[u]));
		else re=min(re,t1.query(1,1,n,dfn[u],dfn[u]+sze[u]-1)-2*T.query(1,1,n,dfn[u]));
		u=f[top[u]];
	}
	return re+T.query(1,1,n,dfn[ts]);
}
void change(int u)
{
	while(u)
	{
		if(fg[u])
			t2.modify_val(1,1,n,dfn[u],-T.query(1,1,n,dfn[u]));
		else if(sze[son[u]]+1<sze[u])
			t2.modify_val(1,1,n,dfn[u],t1.query(1,1,n,dfn[u]+sze[son[u]]+1,dfn[u]+sze[u]-1)-2*T.query(1,1,n,dfn[u]));
		else t2.modify_val(1,1,n,dfn[u],inf);
		u=f[top[u]];
	}
}
signed main()
{
#if __MY_TEST__
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	n=read(),q=read();
	for(int i=1;i<n;i++)
	{
		int u=read(),v=read(),w=read();
		gra[u].emplace_back(v,w);
		gra[v].emplace_back(u,w);
	}
	dfs(1,0);
	dfs2(1,1);
	T.build(1,1,n);
	for(int i=1;i<=q;i++)
	{
		int op=read();
		if(op==1)
		{
			cout<<ask(read())<<'\n';
		}
		else if(op==2)
		{
			int u=read();
			if(fg[u])
			{
				sum--;
				t1.modify_val(1,1,n,dfn[u],inf);
				fg[u]=0;
			}
			else
			{
				sum++;
				t1.modify_val(1,1,n,dfn[u],T.query(1,1,n,dfn[u]));
				fg[u]=1;
			}
			change(u);
		}
		else
		{
			int u=read(),v=read(),w=read();
			if(dfn[u]>dfn[v]) swap(u,v);
			t1.modify(1,1,n,dfn[v],dfn[v]+sze[v]-1,w-fe[v]);
			t2.modify(1,1,n,dfn[v],dfn[v]+sze[v]-1,fe[v]-w);
			T.modify(1,1,n,dfn[v],dfn[v]+sze[v]-1,w-fe[v]);
			fe[v]=w;
			change(u);
		}
	}
}

```
