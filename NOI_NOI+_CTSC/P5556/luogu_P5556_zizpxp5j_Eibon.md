发现在树上进行一些操作，于是不难联想到树链剖分。

接下来思考异或操作，考虑线性基。

线性基是一种集合，该集合有以下特征：

1. 在序列中的任何一个数都能被线性基中的多个元素异或出来。

2. 线性基中的元素无法异或出 $0$。

3. 在符合上述的两个条件的基础上，线性基的长度要尽可能小。

[线性基](https://www.luogu.com.cn/problem/P3812)的代码如下。

$add$ 函数用来将序列中的每一个数试图插入到线性基中。

先从大到小枚举二进制每一位。

要想对这一位有贡献，则插入的数这一位必须要有 $1$。

其中 $add$ 函数的第一个判断表示对于当前这一位，已经有一个数将所需要的 $1$ 填补上了。那么这个数的这一位 $1$ 就不需要了，我们让这个数异或一下已有的数，将不需要的 $1$ 都抹去。

这样就保证答案的第 $i$ 位为 $1$，且后面没有机会改变第 $i$ 位。

如果当前这一位没有数占据，就把这个数塞进 $d$ 数组，让它对这一位 $1$ 产生贡献。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=50+5;
const int inf=0x3f3f3f3f;
int T=1,n,ans;
int a[maxn],d[maxn];
void add(int x)
{
	for(int i=50;i>=0;i--){
		if(x>>i){
			if(d[i]){
				x^=d[i];
			}
			else{
				d[i]=x;
				break;
			}
		}
	}
}
void solve()
{
    scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		add(a[i]);
	}
	for(int i=50;i>=0;i--){
		ans=max(ans,ans^d[i]);
	}
	printf("%lld\n",ans);
}
signed main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
//dyyyyds
```

最开始笔者想要暴力的对树剖出来的每一条链都丢进线性基里跑。但是这样会超时的。

随后发现，如果有超过 $30$ 个数插入进线性基里了，那么一定会合法。因为点权最大也是小于 $2^{30}$ 的。

对于剩余的情况，直接暴力跑一遍即可，如果插不进去，就说明插入线性基中的元素可以与当前的数异或出 $0$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=1e5+5;
int T=1,n,q,tot,cnt;
int a[maxn],d[35],head[maxn],dfn[maxn],rk[maxn];
int sz[maxn],son[maxn],fa[maxn],tp[maxn],dep[maxn];
string c;
bool flag;
struct edge
{
	int to,nxt;
};
edge e[maxn<<1];
struct Tree
{
	int sum,lz;
};
Tree tree[maxn<<2];
void pushdown(int root)
{
	tree[root<<1].sum^=tree[root].lz;
	tree[root<<1|1].sum^=tree[root].lz;
	tree[root<<1].lz^=tree[root].lz;
	tree[root<<1|1].lz^=tree[root].lz;
	tree[root].lz=0;
}
void build(int root,int l,int r)
{
	if(l==r){
		tree[root].sum=a[rk[l]];
//		cerr<<l<<" "<<rk[l]<<" "<<a[rk[l]]<<endl;
		return;
	}
	int mid=(l+r)>>1;
	build(root<<1,l,mid);
	build(root<<1|1,mid+1,r);
	tree[root].sum=tree[root<<1].sum^tree[root<<1|1].sum;
}
void update(int root,int l,int r,int L,int R,int k)
{
	if(L<=l&&r<=R){
		tree[root].sum^=k;
		tree[root].lz^=k;
		return;
	}
	if(tree[root].lz) pushdown(root);
	int mid=(l+r)>>1;
	if(L<=mid){
		update(root<<1,l,mid,L,R,k);
	}
	if(R>mid){
		update(root<<1|1,mid+1,r,L,R,k);
	}
	tree[root].sum=tree[root<<1].sum^tree[root<<1|1].sum;
}
int query(int root,int l,int r,int x)
{
	if(l==r){
		return tree[root].sum;
	}
	int mid=(l+r)>>1;
	if(tree[root].lz) pushdown(root);
	if(x<=mid){
		return query(root<<1,l,mid,x);
	}
	else{
		return query(root<<1|1,mid+1,r,x);
	}
}
void add(int u,int v)
{
	e[++tot]={v,head[u]};
	head[u]=tot;
}
void ins(int x)
{
//	cerr<<x<<endl;
	for(int i=30;i>=0;i--){
		if(x>>i){
			if(d[i]){
				x^=d[i];
			}
			else{
				d[i]=x;
				return;
			}
		}
	}
	flag=0;
}
void dfs1(int u,int pa)
{
	sz[u]=1;
	fa[u]=pa;
	dep[u]=dep[pa]+1;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==pa){
			continue;
		}
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]){
			son[u]=v;
		}
	}
}
void dfs2(int u,int top_pa)
{
	dfn[u]=++cnt;
	rk[cnt]=u;
	tp[u]=top_pa;
//	cerr<<u<<" "<<cnt<<endl;
	if(son[u]){
		dfs2(son[u],top_pa);
	}
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa[u]||v==son[u]){
			continue;
		}
		dfs2(v,v);
	}
}
void uv_update(int u,int v,int w)
{
	while(tp[u]!=tp[v]){
		if(dep[tp[u]]<dep[tp[v]]){
			swap(u,v);
		}
		update(1,1,n,dfn[tp[u]],dfn[u],w);
		u=fa[tp[u]];
	}
	if(dep[u]<dep[v]){
		swap(u,v);
	}
	update(1,1,n,dfn[v],dfn[u],w);
}
int LCA(int u,int v)
{
	while(tp[u]!=tp[v]){
		if(dep[tp[u]]<dep[tp[v]]){
			swap(u,v);
		}
		u=fa[tp[u]];
	}
	if(dep[u]<dep[v]){
		swap(u,v);
	}
	return v;
}
void jumping(int u,int v)
{
	for(int i=u;i!=v;i=fa[i]){
//		cerr<<i<<endl;
		ins(query(1,1,n,dfn[i]));
	}
}
void solve()
{
    scanf("%lld%lld",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
	}
	for(int i=1;i<n;i++){
		int u,v;
		scanf("%lld%lld",&u,&v);
		add(u,v);add(v,u);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	while(q--){
		cin>>c;
		int u,v;
		scanf("%lld%lld",&u,&v);
		if(c[0]=='U'){
			int w;
			scanf("%lld",&w);
			uv_update(u,v,w);
		}
		else{
			int l=LCA(u,v);
			if(dep[u]+dep[v]-2*dep[l]>29){
				puts("YES");
				continue;
			}
			memset(d,0,sizeof d);
			flag=1;
			jumping(u,l);
			jumping(v,l);
			ins(query(1,1,n,dfn[l]));
			if(!flag){
				puts("YES");
			}
			else{
				puts("NO");
			}
		}
	}
}
signed main()
{
//	freopen("1.in","r",stdin);
//	freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
```
