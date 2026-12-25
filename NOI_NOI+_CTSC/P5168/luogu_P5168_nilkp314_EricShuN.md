# P5168 xtq 玩魔塔 题解

## 闲话

双倍经验是宝可梦大师，没想到题解也有双倍经验，那就来写一下吧。

## 题目大意

给定一个 $n$ 个点 $m$ 条边的无向图，每个点有一个宝石种类，每条边有一个怪物需要 $t$ 点血量才能击杀。给定三种操作：

- 给定一个值 $y$，从一个点出发，不能经过需要血量超过 $y$ 的边，询问最多能捡到多少种类不同的宝石。
- 查询从一个点到另一个点所需的最小血量。
- 修改一个点的宝石种类。

## 前置知识

带修莫队，克鲁斯卡尔重构树，倍增，LCA。

## 思路

注意到修改操作只修改种类，边权（怪物血量）永远不变。我们考虑用克鲁斯卡尔重构树。

### 操作 2

从一个点到另一个点所需的最小血量，就是两点之间所有路径中**最大边权的最小值**，即**最小瓶颈路**。

如果要从一个点到另外一个点，那么路径上每条边的边权都必须不超过当前血量，所以这条路径的瓶颈就是路径上边权的最大值。我们要让这个最大值最小。

### 操作 3

从点 $x$ 出发，当前血量限制为 $y$，那么他能经过的所有边的边权都必须不超过 $y$。也就是说，他只能在与 $x$ 连通、且连通所需边权不超过 $y$ 的连通块内移动。

### 克鲁斯卡尔重构树

将原图的 $m$ 条边按边权升序排序，依次合并。每合并两个连通块，就新建一个内部节点，权值为当前边的边权。

这颗重构树具有以下性质：

- 叶子节点就是原节点，叶子权值设为 $0$（因为点本身没有血量要求）。
- 内部节点 $u$ 的权值 $val_u$ 就是使 $u$ 子树连通的最小血量上限。
- 内部节点的权值具有单调性：从叶子往上走，权值单调不降。

### 用重构树解决操作 2

在克鲁斯卡尔重构树上，两点 $x, y$ 的 LCA 的权值就是它们之间最小瓶颈路的最大边权，即操作 2 的答案。

因为 LCA 恰好是“使 $x$ 和 $y$ 连通的那条边”，它的权值就是路径上必须承受的最大血量。

### 用重构树解决操作 3

如果从节点 $x$ 出发，当前血量限制为 $y$，那么他能经过的点就是最高的权值不超过 $y$ 的祖先 $now$ 的子树内的所有叶子。

如何找到这个 $now$ 呢？我们考虑用倍增！$fath_{i,j}$ 表示节点 $i$ 的第 $2^j$ 祖先。不断向上跳找到最高的权值不超过 $y$ 的节点。

找到这个节点以后，如何维护他子树内的叶子节点不同的种类数呢？我们在重构树的时候给叶子节点的种类赋好值，然后内部节点的值就是零，到时候统计的时候跳过就好了。

子树嘛，我们不难想到 $\text{dfn}$ 序。对于节点 $u$ 的子树，它在 $\text{dfn}$ 上是连续的一段即从 $dfn_u$ 到 $dfn_u+sz_u-1$，其中 $sz_u$ 表示 $u$ 的子树大小。那么我们就可以将这个子树问题转化为区间问题。

现在就成了非常经典的莫队问题了，因为还有修改，那就用带修莫队。

具体的实现可以看我的代码。

## 代码参考与一些注意事项

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,q;
const int maxn=2e5+5;
const int maxm=3e5+5;
int p[maxn],fath[maxn][21],ans[maxn];
struct node1{
	int u,v,w;
}edge[maxm];
int fa[maxn],edgecnt;
int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
int cnt,val[maxn];
vector<int> tr[maxn];
bool cmp(node1 x,node1 y){
	return x.w<y.w;
}
struct node2{
	int l,r,t,id;
}ask[maxn];
struct node3{
	int pos,k;
}update[maxn];
int updatecnt,askcnt;
int lst[maxn],son[maxn],sz[maxn],dep[maxn],dfn[maxn],rk[maxn],dfncnt;
int optype[maxn];
struct node4{
	int op,x,y;
}ops[maxn];
int cols[maxn];
int colcnt;
void dfs1(int u,int last){
	fath[u][0]=last;
	lst[u]=last;
	dep[u]=dep[lst[u]]+1;
	sz[u]=1;
	for(int next:tr[u]){
		if(next==lst[u]) continue;
		dfs1(next,u);
		sz[u]+=sz[next];
	}
	int maxsz=0;
	for(int next:tr[u]){
		if(next==lst[u]) continue;
		if(sz[next]>maxsz){
			maxsz=sz[next];
			son[u]=next;
		}
	}
}
void dfs2(int u,int t){
	dfn[u]=++dfncnt;
	rk[dfncnt]=u;
	if(!son[u]) return ;
	dfs2(son[u],t);
	for(int next:tr[u]){
		if(next==lst[u]||next==son[u]) continue;
		dfs2(next,next);
	}
}
int block_sz;
bool cmp2(node2 x,node2 y){
	int blockx=x.l/block_sz,blocky=y.l/block_sz;
	if(blockx!=blocky) return blockx<blocky;
	int blockrx=x.r/block_sz,blockry=y.r/block_sz;
	if(blockrx!=blockry) return blockrx<blockry;
	return x.t<y.t;
}
int num[maxn],nowans;
void del(int x){
	num[p[rk[x]]]--;
	if(num[p[rk[x]]]==0&&p[rk[x]]) nowans--;
}
void add(int x){
	num[p[rk[x]]]++;
	if(num[p[rk[x]]]==1&&p[rk[x]]) nowans++;
}
int lowerid(int x){
	return lower_bound(cols+1,cols+1+colcnt,x)-cols;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0); 
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++){
		cin>>p[i];
		val[i]=0;
		cols[++colcnt]=p[i];
	}
	for(int i=1;i<=m;i++){
		int u,v,t;
		cin>>u>>v>>t;
		edge[++edgecnt]={u,v,t};
	}
	for(int i=1;i<=q;i++){
		cin>>ops[i].op>>ops[i].x>>ops[i].y;
		if(ops[i].op==1) cols[++colcnt]=ops[i].y;
	}
	sort(cols+1,cols+1+colcnt);
	int tmpp=1;
	for(int i=2;i<=colcnt;i++){
		if(cols[i]!=cols[tmpp]) cols[++tmpp]=cols[i];
	}
	colcnt=tmpp;
	for(int i=1;i<=n;i++) p[i]=lowerid(p[i]);
	for(int i=1;i<=q;i++){
		if(ops[i].op==1) ops[i].y=lowerid(ops[i].y);
	}
	cnt=n;
	for(int i=1;i<maxn;i++) fa[i]=i;
	sort(edge+1,edge+1+edgecnt,cmp);
	for(int i=1;i<=edgecnt;i++){
		int fa_u=find(edge[i].u),fa_v=find(edge[i].v);
		if(fa_u!=fa_v){
			cnt++;
			fa[fa_u]=cnt;
			fa[fa_v]=cnt;
			tr[cnt].push_back(fa_u);
			tr[cnt].push_back(fa_v);
			tr[fa_u].push_back(cnt);
			tr[fa_v].push_back(cnt);
			val[cnt]=edge[i].w;
		}
	}
	block_sz=pow(cnt,2.0/3.0);
	dfs1(cnt,0);
	dfs2(cnt,cnt);
	for(int j=1;j<=20;j++){
		for(int i=1;i<=cnt;i++){
			fath[i][j]=fath[fath[i][j-1]][j-1];
		}
	}
	for(int i=1;i<=q;i++){
		int op=ops[i].op,x=ops[i].x,y=ops[i].y;
		if(op==1){
			updatecnt++;
			update[updatecnt]={dfn[x],y};
			optype[i]=1;
		}
		if(op==2){
			optype[i]=2;
			int u=x,v=y;
			if(dep[u]<dep[v]) swap(u,v);
			for(int j=20;j>=0;j--)
				if(dep[fath[u][j]]>=dep[v]) u=fath[u][j];
			if(u!=v){
				for(int j=20;j>=0;j--)
					if(fath[u][j]!=fath[v][j]){
						u=fath[u][j];
						v=fath[v][j];
					}
				u=fath[u][0];
			}
			ans[i]=val[u];
		}
		if(op==3){
			optype[i]=3;
			int now=x;
			for(int j=20;j>=0;j--){
				if(fath[now][j]&&val[fath[now][j]]<=y) now=fath[now][j];
			}
			++askcnt;
			ask[askcnt].l=dfn[now];
			ask[askcnt].r=dfn[now]+sz[now]-1;
			ask[askcnt].t=updatecnt;
			ask[askcnt].id=i;
		}
	}
	sort(ask+1,ask+1+askcnt,cmp2);
	int nowl=1,nowr=0,nowt=0;
	for(int i=1;i<=askcnt;i++){
		int l=ask[i].l,r=ask[i].r;
		while(nowl>l) add(--nowl);
		while(nowr<r) add(++nowr);
		while(nowl<l) del(nowl++);
		while(nowr>r) del(nowr--);
		while(nowt<ask[i].t){
			nowt++;
			if(l<=update[nowt].pos&&update[nowt].pos<=r){
				del(update[nowt].pos);
				num[update[nowt].k]++;
				if(num[update[nowt].k]==1) nowans++;
			}
			swap(p[rk[update[nowt].pos]],update[nowt].k);
		}
		while(nowt>ask[i].t){
			if(l<=update[nowt].pos&&update[nowt].pos<=r){
				del(update[nowt].pos);
				num[update[nowt].k]++;
				if(num[update[nowt].k]==1) nowans++;
			}
			swap(p[rk[update[nowt].pos]],update[nowt].k);
			nowt--;
		}
		ans[ask[i].id]=nowans;
	}
	for(int i=1;i<=q;i++){
		if(optype[i]==2||optype[i]==3) cout<<ans[i]<<"\n";
	}
	return 0;
}
```
::::

**不要忘记离散化宝石种类。**

**别乱开 long long 会被卡常。**
