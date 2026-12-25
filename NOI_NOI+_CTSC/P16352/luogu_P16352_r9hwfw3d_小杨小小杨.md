## 题意：

给定一张无向联通图，每个点有一个点权。有三个操作：
1. 求删除后能使 $s_1,s_2,..,s_q$ 不连通的点的点权最小值。
2. 求删除后能使 $s_1,s_2,..,s_q$ 不连通的点的点权之和。
3. 将 $x$ 号点点权修改为 $v$。

## 思路：

题目可以转化为以下操作：

1. 求原图中节点为 $s_1,s_2,..,s_q$ 的子图中割点的点权最小值。
2. 求原图中节点为 $s_1,s_2,..,s_q$ 的子图中割点的点权之和。
3. 将 $x$ 号点点权修改为 $v$。

要快速求割点，考虑用广义圆方树维护。

### 广义圆方树：

推荐阅读：[【算法学习】圆方树](https://blog.csdn.net/weixin_30525825/article/details/99786999)

圆点是原图上的点，方点是我们新创建的点。

对于原图上每一个点双联通分量，建立一个新的方点，使当前点双联通分量中的所有圆点都连向这个新建立的方点。在跑完所有的建边后，删除图上原有的所有边。

因为当两个点双联通分量“肩并肩”靠在一起时，肯定可以组成一个更大的点双连通分量，所以可以证明不存在两个方点之间有连边的情况。

因为当前点必然至少被包含在一个点双联通分量之中（自己一个也算），所有可以证明不存在两个圆点之间有连边的情况。

所以可以得出圆方树上，必然是圆点与方点交错出现。

如果当前圆点是非叶子节点，说明当前圆点同时可以属于两个及更多的点双联通分量且这些点双联通分量无法再组合成一个更大的点双联通分量，易证当前的圆点是割点。

### 算法思路

利用圆方树的隐藏性质：圆方树满足树的性质。

考虑广义圆方树对原图进行处理，那么不难发现题目变成了：

1. 求圆方树上包含 $s_1,s_2,..,s_q$ 的最小连通块中非叶子节点和给定节点的圆点的点权最小值。
2. 求圆方树上包含 $s_1,s_2,..,s_q$ 的最小连通块中非叶子节点和给定节点的圆点的点权之和。
3. 将 $x$ 号点点权修改为 $v$。

此时变成了树上链的操作，考虑使用树剖+线段树维护。

如果暴力构造连通块，很明显复杂度是过不去的。

考虑根据节点的深度优先序进行枚举。

不难发现，当每次都按照深度优先序走过 $(a_1,a_2),(a_2,a_3),...,(a_n,a_1)$ 后，除去每次操作的两点的最近公共祖先外，每个点都会被走两遍，那么直接不考虑这个祖先，这个祖先放到最后再去考虑。

将方点的权值设为无穷大，每次操作将给出的点的权值也设置为无穷大，这样就可以排除方点和给出点的点权所造成的干扰了。

查询最大值时也不必理会这个走两遍，查询总和时除个二就行。

## Code：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10,inf=1e9+7;
int dfn[N],las[N],st[N],head[N],Head[N],val[N],s[N],x,y,n,m,RT,ch,vals,cnt,tot,Tot,q,l,addpoint;

struct Tree{int fa,dep,id,top,st,son,val;}T[N];
struct Node{int mi,sum;};
struct Edge{int to,nex;}edge[N*2],Edge[N*2];
void ins(int x,int y){edge[tot].to=y;edge[tot].nex=head[x];head[x]=tot++;}
void ins_orb(int x,int y){Edge[Tot].to=y;Edge[Tot].nex=Head[x];Head[x]=Tot++;}

struct SGT{
	Node f[N*4];
	void pushup(int numk){f[numk].mi=min(f[numk<<1].mi,f[numk<<1|1].mi);f[numk].sum=f[numk<<1].sum+f[numk<<1|1].sum;}
	void build(int numk,int l,int r){
		if (l==r) f[numk].mi=T[l].val,f[numk].sum=(T[l].val==inf?0:T[l].val);
		else{
			int mid=(l+r)>>1;
			build(numk<<1,l,mid);
			build(numk<<1|1,mid+1,r);
			pushup(numk);
		}
	}
	int querymin(int numk,int fl,int fr,int l,int r){
		if (fl>r||fr<l) return 0;
		if (fl<=l&&r<=fr) return f[numk].mi;
		else{
			int mid=(l+r)>>1;
			if (mid>=fr) return querymin(numk<<1,fl,fr,l,mid);
			else if (mid<fl) return querymin(numk<<1|1,fl,fr,mid+1,r);
			else return min(querymin(numk<<1,fl,fr,l,mid),querymin(numk<<1|1,fl,fr,mid+1,r));
		} 
	}
	int querysum(int numk,int fl,int fr,int l,int r){
		if (fl>r||fr<l) return 0;
		if (fl<=l&&r<=fr) return f[numk].sum;
		else{
			int mid=(l+r)>>1;
			if (mid>=fr) return querysum(numk<<1,fl,fr,l,mid);
			else if (mid<fl) return querysum(numk<<1|1,fl,fr,mid+1,r);
			else return querysum(numk<<1,fl,fr,l,mid)+querysum(numk<<1|1,fl,fr,mid+1,r);
		} 
	}
	int update(int numk,int x,int val,int l,int r){
		if (l==r) f[numk].mi=val,f[numk].sum=(val==inf?0:val);
		else{
			int mid=(l+r)>>1;
			if (mid>=x) update(numk<<1,x,val,l,mid);
			else update(numk<<1|1,x,val,mid+1,r);
			pushup(numk);
		}
	}
}f;

void tarjan(int u,int fa){
	dfn[u]=las[u]=++cnt;
	st[++l]=u;
	for (int i=head[u];~i;i=edge[i].nex){
		int v=edge[i].to;
		if (v==fa) continue;
		if (!dfn[v]){
			tarjan(v,u);
			if (las[v]>=dfn[u]){
				addpoint++;
				while (1){ins_orb(st[l],addpoint);ins_orb(addpoint,st[l]);if (st[l--]==v) break;}
				ins_orb(u,addpoint);ins_orb(addpoint,u);
			}
			las[u]=min(las[u],las[v]);
		}
		else las[u]=min(las[u],dfn[v]);
	}
}

void dfs1(int u,int dep,int fa){
	int ms=-1;
	T[u].fa=fa;T[u].dep=dep;T[u].st=1;
	for (int i=Head[u];~i;i=Edge[i].nex){
		int v=Edge[i].to;
		if (v==fa) continue;
		dfs1(v,dep+1,u);
		T[u].st+=T[v].st;
		if (T[v].st>ms) ms=T[v].st,T[u].son=v;
	}
}
void dfs2(int u,int top){
	T[u].top=top;T[u].id=++cnt;T[cnt].val=val[u];
	if (!T[u].son) return;
	dfs2(T[u].son,top);
	for (int i=Head[u];~i;i=Edge[i].nex){
		int v=Edge[i].to;
		if (v==T[u].son||v==T[u].fa) continue;
		dfs2(v,v);
	}
}
int query1(int x,int y){
	int ans=inf;
	while (T[x].top!=T[y].top){
		if (T[T[x].top].dep<T[T[y].top].dep) swap(x,y);
		ans=min(ans,f.querymin(1,T[T[x].top].id,T[x].id,1,addpoint));
		x=T[T[x].top].fa;
	}
	if (T[x].dep>T[y].dep) swap(x,y);
	ans=min(ans,f.querymin(1,T[x].id,T[y].id,1,addpoint));
	return ans;
}
int query2(int x,int y,int isfinal){
	int ans=0;
	while (T[x].top!=T[y].top){
		if (T[T[x].top].dep<T[T[y].top].dep) swap(x,y);
		ans=ans+f.querysum(1,T[T[x].top].id,T[x].id,1,addpoint);
		x=T[T[x].top].fa;
	}
	if (T[x].dep>T[y].dep) swap(x,y);
	ans=ans+f.querysum(1,T[x].id+1,T[y].id,1,addpoint);
	if (isfinal) ans+=f.querysum(1,T[x].id,T[x].id,1,addpoint)*2;
	return ans;
}
void update(int x,int val){f.update(1,T[x].id,val,1,addpoint);}

bool cmp(int x,int y){return T[x].id<T[y].id;}

signed main(){
	scanf("%lld%lld",&n,&m);addpoint=n;
	memset(head,-1,sizeof(head));
	memset(Head,-1,sizeof(Head));
	for (int i=1;i<=n;i++) scanf("%lld",&val[i]);
	for (int i=1;i<=m;i++) scanf("%lld%lld",&x,&y),ins(x,y),ins(y,x);
	tarjan(1,-1);
	for (int i=n+1;i<=addpoint;i++) val[i]=inf;
	cnt=0;dfs1(1,1,-1);dfs2(1,1);
	f.build(1,1,addpoint);
	scanf("%lld",&RT);
	while (RT--){
		scanf("%lld",&ch);
		if (ch==1||ch==2){
			int ans=(ch==1?inf:0);
			scanf("%lld",&q);
			for (int i=1;i<=q;i++) scanf("%lld",&s[i]),update(s[i],inf);
			sort(s+1,s+q+1,cmp);
			for (int i=1;i<q;i++) (ch==1?ans=min(ans,query1(s[i],s[i+1])):ans+=query2(s[i],s[i+1],0));
			if (ch==1) ans=min(ans,query1(s[1],s[q]));
			else ans+=query2(s[1],s[q],1);
			if (ans==inf||ans==0) printf("-1\n");
			else printf("%lld\n",ans/ch);
			for (int i=1;i<=q;i++) update(s[i],val[s[i]]);
		}
		else scanf("%lld%lld",&x,&vals),update(x,vals),val[x]=vals;
	}
	return 0;
}
```
