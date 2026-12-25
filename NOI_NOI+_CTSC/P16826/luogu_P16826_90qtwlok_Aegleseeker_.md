**建议所有过了的人用 [这篇帖子](https://www.luogu.com.cn/discuss/1303335) 中的数据测一下自己的代码，本题的数据非常弱。怒写 5k 代码交上去直接过了结果发现讨论区小数据全错了没绷住。**

真是一坨酣畅淋漓的史啊！

一开始想的是维护直径合并，但后来以为太困难就换了个做法。

容易发现一次操作是将某个连通块缩成以 $v$ 为根的菊花。当 $v$ 不是 $u$ 的祖先时，操作等价于将 $v$ 的子树缩成菊花；当 $v$ 是 $u$ 的祖先时，操作等价于将整棵树了除了 $u$ 方向 $v$ 的第一个儿子的子树缩成菊花。注意到这两种情况中每次被缩成菊花的点都在 dfn 上形成连续区间，因此可以用一棵线段树维护每个点所对应的菊花的根，注意这里需要区别被缩时的两种情况。

先求出初始直径，预处理出初始每个点到最远点的距离。显然修改后答案不会变劣，因此这个初始最远距离可以作为一个下界。

接下来考虑什么情况下答案会变大，显然若选择的点在 $s$ 的菊花外则对答案是无影响的，那么会造成答案增加的情况只有选择的点在 $s$ 所在菊花内的情况。在线段树上查询 $s$ 所在菊花的根后，问题转换成求这个菊花里除了 $s$ 外到菊花的根的最远点。于是只需预处理出到这个根的最远点和次远点即可。

因此，我们需预处理出：

- $u$ 子树内到 $u$ 的最长链、次长链以及所对应的点。
- 整棵树除去 $v$ 子树到 $u=fa_v$ 的最长链、次长链以及所对应的点。

子树内的信息可以树形 dp 求出，子树外的信息可以换根后用 dfn 线段树维护。复杂度 $O(n\log n)$。

**强烈建议对着代码理解，这样也方便 hack 我的代码。**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,q;
vector<pair<int,int> > g[N];
int f[N][20],deep[N],sz[N],dfn[N],dfn2[N],dfntot;
long long sum[N];
long long mxlen[N];
void dfslen(int u,int fa){
	for(auto v:g[u]){
		if(v.first==fa) continue;
		mxlen[v.first]=mxlen[u]+v.second,dfslen(v.first,u);
	}
}
int lca(int u,int v){
	if(deep[u]<deep[v]) swap(u,v);
	for(int i=19;i>=0;i--) if(deep[f[u][i]]>=deep[v]) u=f[u][i];
	if(u==v) return u;
	for(int i=19;i>=0;i--) if(f[u][i]!=f[v][i]) u=f[u][i],v=f[v][i];
	return f[u][0];
}
int find(int u,int v){
	for(int i=19;i>=0;i--) if(f[u][i]&&deep[f[u][i]]>deep[v]) u=f[u][i];
	return u;
}
long long dist(int u,int v){
	return sum[u]+sum[v]-2*sum[lca(u,v)];
}
struct node{
	long long mx,mxpos,mx2,mx2pos;
}in[N],out[N];
node merge(node x,node y,int w){
	if(y.mx+w>=x.mx){
		if(y.mx2pos&&y.mx2+w>=x.mx) x.mx2=y.mx2+w,x.mx2pos=y.mx2pos;
		else x.mx2=x.mx,x.mx2pos=x.mxpos;
		x.mx=y.mx+w,x.mxpos=y.mxpos;
	}else if(y.mx+w>=x.mx2) x.mx2=y.mx+w,x.mx2pos=y.mxpos;
	return x;
}
void dfs(int u,int fa){
	f[u][0]=fa,deep[u]=deep[fa]+1,sz[u]=1,dfn[u]=++dfntot,dfn2[dfntot]=u;
	for(int i=1;i<=19;i++) f[u][i]=f[f[u][i-1]][i-1];
	for(auto v:g[u]){
		if(v.first==fa) continue;
		sum[v.first]=sum[u]+v.second;
		dfs(v.first,u);
		sz[u]+=sz[v.first];
	}
}
void dfsdp(int u,int fa){
	in[u]=node{0,u,0,0};
	for(auto v:g[u]){
		if(v.first==fa) continue;
		dfsdp(v.first,u);
		in[u]=merge(in[u],in[v.first],v.second);
	}
}
struct treedp{
	int l,r;
	long long tag;
	node val;
}tdp[N*4];
void pushup(int u){
	tdp[u].val=merge(tdp[u*2].val,tdp[u*2+1].val,0);
}
void builddp(int u,int l,int r){
	tdp[u].l=l,tdp[u].r=r,tdp[u].tag=0;
	if(l==r){
		tdp[u].val=node{dist(1,dfn2[l]),dfn2[l],0,0};
		return;
	}
	int mid=(l+r)/2;
	builddp(u*2,l,mid),builddp(u*2+1,mid+1,r);
	pushup(u);
}
void pushdowndp(int u){
	tdp[u*2].val.mx+=tdp[u].tag;
	if(tdp[u*2].val.mx2pos) tdp[u*2].val.mx2+=tdp[u].tag;
	tdp[u*2].tag+=tdp[u].tag;
	tdp[u*2+1].val.mx+=tdp[u].tag;
	if(tdp[u*2+1].val.mx2pos) tdp[u*2+1].val.mx2+=tdp[u].tag;
	tdp[u*2+1].tag+=tdp[u].tag;		
	tdp[u].tag=0;
}
void updatedp(int u,int l,int r,int x){
	if(l<=tdp[u].l&&tdp[u].r<=r){
		tdp[u].val.mx+=x;
		if(tdp[u].val.mx2pos) tdp[u].val.mx2+=x;
		tdp[u].tag+=x;
		return;
	}
	if(!(l>tdp[u].r||r<tdp[u].l)){
		pushdowndp(u);
		updatedp(u*2,l,r,x),updatedp(u*2+1,l,r,x);
		pushup(u);
	}
}
node querydp(int u,int l,int r){
	if(l<=tdp[u].l&&tdp[u].r<=r){
		return tdp[u].val;
	}
	if(!(l>tdp[u].r||r<tdp[u].l)){
		pushdowndp(u);
		return merge(querydp(u*2,l,r),querydp(u*2+1,l,r),0);
	}
	return node{0,0,0,0};
}
void dfsdp2(int u,int fa){
	for(auto v:g[u]){
		if(v.first==fa) continue;
		out[v.first]=merge(querydp(1,1,dfn[v.first]-1),querydp(1,dfn[v.first]+sz[v.first],n),0);
		updatedp(1,1,n,v.second),updatedp(1,dfn[v.first],dfn[v.first]+sz[v.first]-1,-2*v.second);
		dfsdp2(v.first,u);
		updatedp(1,1,n,-v.second),updatedp(1,dfn[v.first],dfn[v.first]+sz[v.first]-1,2*v.second);
	}
}
struct tree{
	int l,r,id,tag;
}t[N*4];
void build(int u,int l,int r){
	t[u].l=l,t[u].r=r,t[u].tag=0;
	if(l==r){
		t[u].id=dfn2[l];
		return;
	}
	int mid=(l+r)/2;
	build(u*2,l,mid),build(u*2+1,mid+1,r);
}
void pushdown(int u){
	if(!t[u].tag) return;
	t[u*2].id=t[u*2].tag=t[u*2+1].id=t[u*2+1].tag=t[u].tag;
	t[u].tag=0;
}
void update(int u,int l,int r,int x){
	if(l>r) return;
	if(l<=t[u].l&&t[u].r<=r){
		t[u].id=t[u].tag=x;
		return;
	}
	if(!(l>t[u].r||r<t[u].l)){
		pushdown(u);
		update(u*2,l,r,x),update(u*2+1,l,r,x);
	}
}
int queryid(int u,int x){
	if(t[u].l==t[u].r) return t[u].id;
	pushdown(u);
	if(x<=t[u*2].r) return queryid(u*2,x);
	else return queryid(u*2+1,x);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v,w;
		cin>>u>>v>>w;
		g[u].push_back({v,w}),g[v].push_back({u,w});
	}
	dfs(1,0),dfsdp(1,0);
	builddp(1,1,n);
	dfsdp2(1,0);
	dfslen(1,0);
	int pos=0,pos2=0;
	long long tmp=0;
	for(int i=1;i<=n;i++) if(mxlen[i]>tmp) tmp=mxlen[i],pos=i;
	mxlen[pos]=0,dfslen(pos,0);
	tmp=0;
	for(int i=1;i<=n;i++) if(mxlen[i]>tmp) tmp=mxlen[i],pos2=i;
	for(int i=1;i<=n;i++) mxlen[i]=max(dist(i,pos),dist(i,pos2));
	build(1,1,n);
	cin>>q;
	while(q--){
		int op;
		cin>>op;
		if(op==1){
			int u,v;
			cin>>u>>v;
			if(queryid(1,dfn[v])!=v) continue;
			if(lca(u,v)!=v){
				update(1,dfn[v],dfn[v]+sz[v]-1,v);
				continue;
			}
			int p=find(u,v);
			update(1,1,dfn[p]-1,-p),update(1,dfn[p]+sz[p],n,-p);
		}else{
			int s;
			cin>>s;
			int id=queryid(1,dfn[s]);
			long long ans=mxlen[s];
			if(id>0){
				if(s==in[id].mxpos) ans=max(ans,in[id].mx+in[id].mx2);
				else ans=max(ans,dist(s,id)+in[id].mx);
			}else{
				id=-id;
				if(s==out[id].mxpos) ans=max(ans,out[id].mx+out[id].mx2);
				else ans=max(ans,dist(s,f[id][0])+out[id].mx);
			}
			cout<<ans<<'\n';
		}
	}
	return 0;
}
```
