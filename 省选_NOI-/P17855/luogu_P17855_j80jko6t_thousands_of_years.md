update: 新加了最后那个做法的代码，但是不知道为什么这个做法的评测波动这么大。
### subtask 1
用堆去进行模拟即可。
### subtask 2
使用双 $\log$ 或大常数单 $\log$ 做法或非线性空间单 $\log$ 做法可以通过这一档部分分，如树剖加线段树，可持久化线段树加堆等等。
### subtask 3

序列并查集可以做到严格线性，下文并查集都是序列并查集。

使用 $O(n)$ 或者小常数单 $\log$ 线性空间做法可以通过。

前者我们考虑将堆操作看作是一种匹配，每一次 $2$ 操作往前缀 $1$ 操作中剩下来的最大的数匹配，那么反过来，我们视作用 $1$ 操作中的数去匹配 $2$ 操作。

考虑转换角度后，之前的操作变成了什么，其实就是对于每个 $1$ 操作中加入的值取出来，根据从大到小的顺序向它之后第一个还没被匹配的 $2$ 操作进行匹配，容易发现相同大小的顺序无影响。

向它之后第一个还没被匹配的 $2$ 操作进行匹配可以使用并查集，那么就会 $O(n^2)$ 了，考虑优化。

我们肯定不能够直接拆出来每个 $1$ 操作中加入的值，我们发现 $2$ 操作的个数是 $O(n)$ 级别，$1$ 操作中的数会被大量浪费。

我们考虑从大到小枚举数，然后找出包含它的操作集合，由于是一个 $1$ 操作是到根链加入，所以包含它的操作集合就是它子树中出现的 $1$ 操作。

如果一个 $1$ 操作当前没法向后匹配，那么以后也不会再匹配了，我们就可以把它删掉，这样每个 $1$ 操作最多被无效计算 $1$ 次，使用 $dfn$ 序上维护并查集来枚举子树节点即可。

::::info[code:并查集]
```cpp
#include<bits/stdc++.h>
using namespace std;
char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int rd()
{
	int x=0,f=1;
	char ch=nc();
	while(ch<48||ch>57)
	{
		if(ch=='-')
			f=-1;
		ch=nc();
	}
	while(ch>=48&&ch<=57)
		x=x*10+ch-48,ch=nc();
	return x*f;
}

const int N=2e6+9;
int m,n,a[N],opt[N],x[N],pre[N],ans[N],f[N],dfn[N],out[N],suf[N],in[N];
int to[N];
namespace TREE
{
	int ne[N],to[N],h[N],cnt;
	inline void add(int u,int v)
	{
		++cnt;
		to[cnt]=v;
		ne[cnt]=h[u];
		h[u]=cnt;
	}
}
int find(int u)
{
	if(pre[u]==u) return u;
	return pre[u]=find(pre[u]);
}
int get(int u)
{
	if(suf[u]==u) return u;
	return suf[u]=get(suf[u]);
}
int tot;
void dfs(int u)
{
	dfn[u]=++tot;
	for(int i=TREE::h[u];i;i=TREE::ne[i])
	{
		int v=TREE::to[i];
		dfs(v);
	}
	out[u]=tot;
}
int bel[N],L[N],bell[N];
signed main()
{
	m=rd(),n=rd();
	for(int i=1;i<=m;i++){
		f[i]=rd();
		if(f[i]!=0)
			TREE::add(f[i],i);
	}
	for(int i=1;i<=m;i++)
	{
		if(!dfn[i])
		{
			dfs(i);
		}
	}
	for(int i=1;i<=m;i++){
		a[i]=rd(),in[a[i]]++;
	}
	for(int i=1;i<=m;i++)
		in[i]+=in[i-1],L[i]=in[i-1]+1;
	int oppp=in[m];
	for(int i=1;i<=m;i++){
		to[L[a[i]]++]=i;
	}
	for(int i=1;i<=m;i++)
		in[i]=L[i]=0;
	for(int i=1;i<=n;i++)
	{
		opt[i]=rd();
		if(opt[i]==1)
			x[i]=rd();
	}
	int last=n+1;
	pre[n+1]=n+1;
	for(int i=n;i>=1;i--)
	{
		if(opt[i]==1)
			in[dfn[x[i]]]++;
		else
			last=i;
		pre[i]=last;
	}
	for(int i=1;i<=m;i++)
		in[i]+=in[i-1],L[i]=in[i-1]+1;
	for(int i=1;i<=in[m];i++)
		suf[i]=i;
	suf[in[m]+1]=in[m]+1;
	for(int i=1;i<=n;i++)
	{
		if(opt[i]==1)
		{
			bel[L[dfn[x[i]]]++]=i;
		}
	}
	for(int i=1;i<=m;i++)
	{
		L[i]=in[i-1]+1;
	}
	for(int i=oppp;i>=1;i--)
	{
		int v=to[i];
		int pos=get(L[dfn[v]]);
		while(pos<=in[out[v]])
		{
			int pp=bel[pos];
			int res=find(pp);
			if(res==n+1)
				suf[pos]=get(pos+1);
			else{
				ans[res]=a[v];
				pre[res]=find(res+1);
			}
			pos=get(pos+1);
		}
	}
	int opp=0;
	long long Ans=0;
	for(int i=1;i<=n;i++)
		if(opt[i]==2){
			opp++;
			Ans=Ans^(1ll*ans[i]*opp);
		}
	cout<<Ans;
	return 0;
}
```

::::

再来考虑一些小常数单 $\log$ 没法卡的做法，其实就是把双 $\log$ 中的某一做法去重一下。

考虑对它使用重链剖分，那么那么可以划分成 $\log$ 段 $dfn$ 区间，然后每个区间维护一个区间最大值塞入堆里，删除最大值就是划成两部分，直接做是 $O(n\log^2 n)$ 的。

但是发现每一次划分的 $\log$ 段 $dfn$ 区间，其实都是重链头到某一个点的链，也就是说 $1$ 操作产生的 $dfn$ 区间本质只有 $n$ 种，我们对于每次 $1$ 操作产生的区间，记录一个 $cnt$ 数组，代表重链头到当前点这个区间被加入了几次，只有 $cnt_i =1$ 或 $cnt_i =0$ 再进行操作。由于 $2$ 操作一次只会影响 $1$ 个区间，那么每一次把 $2$ 操作影响的区间还是按双 $\log$ 做法处理处理即可。

实现不丑应该是能够通过的，至少我是一遍过了。

以及审核员提出了用堆来维护链条，每次树剖和线段树，各部分用 $O(\log n)$ 时间找到链上最大值拆成两条链的单 $\log$ 做法，应该都是可以通过的。

::::info[code 树剖+堆]
```cpp
#include<bits/stdc++.h>
char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int rd()
{
	int x=0,f=1;
	char ch=nc();
	while(ch<48||ch>57)
	{
		if(ch=='-')
			f=-1;
		ch=nc();
	}
	while(ch>=48&&ch<=57)
		x=x*10+ch-48,ch=nc();
	return x*f;
}

using namespace std;
const int N=1e6+9,inf=1e9,mod=1e9+7;
int n,m,fa[N],siz[N],dep[N],son[N],top[N],dfn[N],tot,cc[N],pre[N];
struct Node{
	int ne,to;
}e[N];
int h[N],cntt;
void add(int u,int v)
{
	e[++cntt].ne=h[u];
	e[cntt].to=v;
	h[u]=cntt;
}
void dfs1(int u)
{
	siz[u]=1;
	dep[u]=dep[fa[u]]+1;
	for(int i=h[u];i;i=e[i].ne)
	{
		int v=e[i].to;
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v])
			son[u]=v;
	}
}
int t[N<<2],a[N];
void dfs2(int u,int topx,int idd)
{
	dfn[u]=++tot;
	cc[tot]=u;
	top[u]=topx;
	if(a[u]>a[idd])
		idd=u;
	pre[u]=idd;
	
	if(son[u])
		dfs2(son[u],topx,idd);
	for(int i=h[u];i;i=e[i].ne)
	{
		int v=e[i].to;
		if(v==son[u]) continue;
		dfs2(v,v,v);
	}
}
void build(int u,int l,int r)
{
	if(l==r){t[u]=cc[l]; return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	if(a[t[u<<1]]>a[t[u<<1|1]])
		t[u]=t[u<<1];
	else
		t[u]=t[u<<1|1];
}
int cnt[N];
#define pii pair<int,int>
struct node{
	int val,l,r,pos;
	inline bool operator < (const node u)const{
		return val<u.val;
	}
};
priority_queue<pii> q;
priority_queue<node> qp;
void update(int x)
{
	while(x)
	{
		cnt[x]++;
		if(cnt[x]==1)
		{
			q.push({a[pre[x]],x});
		}
		x=fa[top[x]];
	}
}
int query(int u,int l,int r,int x,int y)
{
	if(l>=x && r<=y)
	{
		return t[u];
	}
	int mid=(l+r)>>1;
	if(y<=mid)
		return query(u<<1,l,mid,x,y);
	if(x>mid)
		return query(u<<1|1,mid+1,r,x,y);
	int ll=query(u<<1,l,mid,x,y),rr=query(u<<1|1,mid+1,r,x,y);
	if(a[ll]<a[rr])
		return rr;
	return ll;
}
int del()
{
	if(q.empty() && qp.empty()) return 0;
	if(!q.empty() && (qp.empty() || q.top().first>=qp.top().val))
	{
		int u=q.top().second;
		if(pre[u]!=top[u])
		{
			int pos=fa[pre[u]];
			cnt[pos]++;
			if(cnt[pos]==1)
			{
				q.push({a[pre[pos]],pos});
			}
		}
		if(pre[u]!=u){
			int pos=query(1,1,m,dfn[pre[u]]+1,dfn[u]);
			qp.push({a[pos],dfn[pre[u]]+1,dfn[u],pos});
		}
		cnt[u]--;
		if(cnt[u]==0)
			q.pop();
		return a[pre[u]];
	}
	else
	{
//		return 0;
		int res=qp.top().val,l=qp.top().l,r=qp.top().r;
		int u=dfn[qp.top().pos];
		qp.pop();
		if(l!=u){
			int pos=query(1,1,m,l,u-1);
			qp.push({a[pos],l,u-1,pos});
		}
		if(r!=u){
			int pos=query(1,1,m,u+1,r);
			qp.push({a[pos],u+1,r,pos});
		}
		return res;
	}
}
void solve()
{
	m=rd();
	n=rd();
	for(int i=1;i<=m;i++){
		fa[i]=rd();
		if(fa[i]){
			add(fa[i],i);
		}
	}
	for(int i=1;i<=m;i++)
		a[i]=rd();
	for(int i=1;i<=m;i++)
	{
		if(!fa[i])
		{
			dfs1(i);
			dfs2(i,i,i);
		}
	}
	build(1,1,m);
	int cntt=0;
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		int opt=rd(),x;
		if(opt==1)
		{
			x=rd();
			update(x);
		}
		else
		{
			cntt++;
			ans^=1ll*del()*cntt;
		}
	}
	cout<<ans;
}
signed main()
{
	int T=1;
//	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
/*
*/

```

::::

::::info[树剖+线段树的拆链做法]
```cpp
#include<bits/stdc++.h>
char *p1,*p2,buf[100000];
#define nc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
int rd()
{
	int x=0,f=1;
	char ch=nc();
	while(ch<48||ch>57)
	{
		if(ch=='-')
			f=-1;
		ch=nc();
	}
	while(ch>=48&&ch<=57)
		x=x*10+ch-48,ch=nc();
	return x*f;
}

using namespace std;
const int N=1e6+9,inf=1e9,mod=1e9+7;
int n,m,fa[N],siz[N],dep[N],son[N],top[N],dfn[N],tot,cc[N],pre[N],rt[N];
struct Node{
	int ne,to;
}e[N];
int h[N],cntt;
void add(int u,int v)
{
	e[++cntt].ne=h[u];
	e[cntt].to=v;
	h[u]=cntt;
}
void dfs1(int u)
{
	siz[u]=1;
	dep[u]=dep[fa[u]]+1;
	for(int i=h[u];i;i=e[i].ne)
	{
		int v=e[i].to;
		rt[v]=rt[u];
		dfs1(v);
		siz[u]+=siz[v];
		if(siz[son[u]]<siz[v])
			son[u]=v;
	}
}
int t[N<<2],a[N];
void dfs2(int u,int topx,int idd)
{
	dfn[u]=++tot;
	cc[tot]=u;
	top[u]=topx;
	if(a[u]>a[idd])
		idd=u;
	pre[u]=idd;
	
	if(son[u])
		dfs2(son[u],topx,idd);
	for(int i=h[u];i;i=e[i].ne)
	{
		int v=e[i].to;
		if(v==son[u]) continue;
		dfs2(v,v,v);
	}
}
void build(int u,int l,int r)
{
	if(l==r){t[u]=cc[l]; return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	if(a[t[u<<1]]>a[t[u<<1|1]])
		t[u]=t[u<<1];
	else
		t[u]=t[u<<1|1];
}
#define pii pair<int,int>
struct node{
	int val,l,r,pos;
	inline bool operator < (const node u)const{
		return val<u.val;
	}
};
priority_queue<node> qp;
int get(int x)
{
	int val=pre[x];
	while(x)
	{
		if(a[pre[x]]>a[val])
			val=pre[x];
		x=fa[top[x]];
	}
	return val;
}
int query(int u,int l,int r,int x,int y)
{
	if(l>=x && r<=y)
	{
		return t[u];
	}
	int mid=(l+r)>>1;
	if(y<=mid)
		return query(u<<1,l,mid,x,y);
	if(x>mid)
		return query(u<<1|1,mid+1,r,x,y);
	int ll=query(u<<1,l,mid,x,y),rr=query(u<<1|1,mid+1,r,x,y);
	if(a[ll]<a[rr])
		return rr;
	return ll;
}
int ask(int x,int topx)
{
	int val=0;
	while(top[x]!=top[topx])
	{
		if(a[pre[x]]>a[val])
			val=pre[x];
		x=fa[top[x]];
	}
	if(dfn[x]>dfn[topx]) swap(x,topx);
	int pos=pre[x];
	if(topx!=top[x]) 
	pos=query(1,1,m,dfn[x],dfn[topx]);
	if(a[pos]>a[val])
		val=pos;
	return val;
}
int del()
{
	if(qp.empty()) return 0;
	node u=qp.top();
	qp.pop();
	int mid=u.pos;
	if(mid!=u.l)
	{
		int w=ask(fa[mid],u.l);
		qp.push({a[w],u.l,fa[mid],w});
	}
	if(u.r==mid){ 
		return u.val;
	}
	int pos=u.r;
	while(top[pos]!=top[mid]){
		pos=top[pos];
		if(fa[pos]==mid)
			break;
		pos=fa[pos];
	}
	if(fa[pos]!=mid)
	{
		pos=cc[dfn[mid]+1];
	}
	int w=ask(u.r,pos);
	qp.push({a[w],pos,u.r,w});
	return u.val;
}
void solve()
{
	m=rd();
	n=rd();
	for(int i=1;i<=m;i++){
		fa[i]=rd();
		if(fa[i]){
			add(fa[i],i);
		}
	}
	for(int i=1;i<=m;i++)
		a[i]=rd();
	for(int i=1;i<=m;i++)
	{
		if(!fa[i])
		{
			rt[i]=i;
			dfs1(i);
			dfs2(i,i,i);
		}
	}
	build(1,1,m);
	int cntt=0;
	long long ans=0;
	for(int i=1;i<=n;i++)
	{
		int opt=rd(),x;
		if(opt==1)
		{
			x=rd();
			int w=get(x);
			qp.push({a[w],rt[x],x,w});
		}
		else
		{
			cntt++;
			ans^=1ll*del()*cntt;
		}
	}
	cout<<ans;
}
signed main()
{
	int T=1;
//	cin>>T;
	while(T--)
	{
		solve();
	}
	return 0;
}
/*
*/


```

::::
