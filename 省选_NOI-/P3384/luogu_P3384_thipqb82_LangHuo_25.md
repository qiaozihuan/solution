> 每个节点一辈子都被束缚在链子上，是重儿子还是轻儿子在开始前就被决定了，不能改变。
> ——树链剖分
# 树链剖分算法思想
## 引入
题目是对链和子树进行操作，如果直接在树上进行操作并不容易。

但是如果把链和子树换成一个区间的话，就是线段树板子了，我们可以利用转化的思想考虑将链和子树转化为区间。

考虑树的先序排列（样例）：$2\ 1\ 4\ 3\ 5$。

可以发现：**如果一个节点有儿子，那它后面第一个点一定是它的某一个儿子，且它的子树在先序排列中是连续的**。

这很重要，我们可以利用这个性质将链和子树转化为区间。

子树可以直接进行转化，因为一个节点的子树在先序排列中是连续的，但链并不好转化。

这时候就要用到树链剖分了。
## 基础概念
* 有关树的基本知识。

* 一个节点拥有的子树最大的儿子是重儿子，其它儿子是轻儿子。

* 连接重儿子的边是重边，连接轻儿子的边是轻边。

* 重边组成的链为重链。
## DFS

我们在 DFS 求先序排列时，将重儿子放在最前面，作为第一个儿子，那么**在先序排列中重链就是一个连续的区间**了，这对后面的树链剖分很重要。

而且还保持着先序排列的性质，对求子树毫无影响，只是改变了一下顺序。

例如下图，黑色为轻链，其余同色为一条重链。

![](https://cdn.luogu.com.cn/upload/image_hosting/efphmc10.png)

**注意，第 $10$ 个节点也在一条重链上，自己就是重链的开端。**

可以通过两次 DFS，求出我们下面树链剖分要用到的所有信息。

第一次 DFS：
* $dep$：节点深度（树链剖分用）。
* $fa$：父亲节点（树链剖分用）。
* $size$：子树大小（找重儿子和求子树用）。
* $son$：重儿子节点（为第二次 DFS 做准备）。

第二次 DFS：
* $in$：此节点在先序排列中的位置（树链剖分和求子树用）。
* $dfn$：先序排列中此位置是哪个节点（建树用）。
* $top$：重链的开端节点（树链剖分用）。
### 代码
```cpp
void dfs(int u,int father){
//当前节点，其父节点
	dep[u]=dep[father]+1;//节点深度
	fa[u]=father;//父亲节点
	size[u]=1;//子树大小
	int maxsize=-inf;
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(v==father) continue;
		dfs(v,u);
		size[u]+=size[v];
		if(size[v]>maxsize){
			maxsize=size[v];
			son[u]=v;//重儿子
		}
	}
}
void dfs2(int u,int father,int topp){
//当前节点，其父节点，当前节点所在重链的开端
	in[u]=++tot2;//节点先序排列位置
	dfn[tot2]=u;//先序排列中此位置是哪个节点
	top[u]=topp;//链的开端
	if(son[u]) dfs2(son[u],u,topp);//重儿子为第一个儿子
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(v==father || v==son[u]) continue;
		dfs2(v,u,v);
	}
}
```
## 树链剖分
经过上面的 DFS 后，此时链可以很容易地拆成多个重链的一部分（除去连接重链的轻链），也就是多个区间，然后对于每个区间用线段树维护，拆链的过程就是树链剖分。

树链剖分（原链两端点为 $x$ 和 $y$）：
* 如果 $top_x$ 和 $top_y$ 相同，那么他们在一条重链上，特殊计算两个点间的重链区间（从 $in_x$ 到 $in_y$）（注意深度小的放前面）。
* 否则计算开端深度较大的点（假设为 $x$，为 $y$ 同理）从开端到此点的重链区间（从 $in_{top_x}$ 到 $in_x$），并将 $x$ 变为其 $fa_{top_x}$，到达另一条重链。

修改与询问同理。

再把上面的图放一遍，方便理解。

![](https://cdn.luogu.com.cn/upload/image_hosting/efphmc10.png)

比如求 $5$ 和 $6$ 之间的链上的值，$5\ 2\ 1\ 3\ 6$ 树链剖分拆成了 $5/2\ 1/3\ 6$。

有人可能会有疑惑，为什么必须要拆成重链呢？因为这样单次树链剖分时间复杂度约为 $O(\log n)$，如果是随意拆链，最坏情况下时间复杂度可以达到树高。
### 代码
```cpp
void change_chain(int x,int y,int z){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);//取开端深度较大的
		change(1,1,n,in[top[x]],in[x],z);//修改开端到此点的重链区间
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	change(1,1,n,in[x],in[y],z);//特殊修改 x 和 y 间的重链区间
}
int query_chain(int x,int y){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);//取开端深度较大的
		ans+=query(1,1,n,in[top[x]],in[x]);//计算开端到此点的重链区间
		ans%=mod;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	return (ans+query(1,1,n,in[x],in[y]))%mod;//特殊计算 x 和 y 间的重链区间
}
```
## 正确性证明
DFS 部分正确性显然。

树链剖分部分上面已讲过原理，只是将一条链上的节点划分到多条重链上，转化为线段树方便处理的形式。

每次对 $top$ 深度较大的节点进行操作，且一旦 $top$ 相等退出特殊处理，就不会发生越界或多算少算的情况。

正确性也非常显然。

## 时间复杂度分析
线段树单次操作时间复杂度 $O(\log n)$。

单次树链剖分上面已讲过时间复杂度 $O(\log n)$。

总共有 $m$ 次操作。

综上，易得算法整体时间复杂度 $O(m\log^2 n)$。

恭喜你学会了树链剖分！
# AC code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5,inf=0x3f3f3f3f3f3f3f3f;
int n,m,root,mod,a[N],sum[N<<2],lazy[N<<2];
int head[N],nxt[N<<1],ver[N<<1],tot=0;
int size[N],fa[N],dep[N],son[N],in[N],dfn[N],top[N],tot2=0;
//加边
void add(int u,int v){
	ver[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}
//DFS
void dfs(int u,int father){
//当前节点，其父节点
	dep[u]=dep[father]+1;//节点深度
	fa[u]=father;//父亲节点
	size[u]=1;//子树大小
	int maxsize=-inf;
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(v==father) continue;
		dfs(v,u);
		size[u]+=size[v];
		if(size[v]>maxsize){
			maxsize=size[v];
			son[u]=v;//重儿子
		}
	}
}
void dfs2(int u,int father,int topp){
//当前节点，其父节点，当前节点所在重链的开端
	in[u]=++tot2;//节点现位置
	dfn[tot2]=u;//现位置是哪个节点
	top[u]=topp;//链的开端
	if(son[u]) dfs2(son[u],u,topp);//重儿子为第一个儿子
	for(int i=head[u];i;i=nxt[i]){
		int v=ver[i];
		if(v==father || v==son[u]) continue;
		dfs2(v,u,v);
	}
}
//线段树模板
void pushdown(int k,int l,int r,int mid){
	if(!lazy[k]) return;
	lazy[k<<1]+=lazy[k];
	lazy[k<<1]%=mod;
	lazy[k<<1|1]+=lazy[k];
	lazy[k<<1|1]%=mod;
	sum[k<<1]+=lazy[k]*(mid-l+1);
	sum[k<<1]%=mod;
	sum[k<<1|1]+=lazy[k]*(r-mid);
	sum[k<<1|1]%=mod;
	lazy[k]=0;
}
void build(int k,int l,int r){
	if(l==r){
		sum[k]=a[dfn[l]];//注意这里和普通线段树不同
		sum[k]%=mod;
		return;
	}
	int mid=l+r>>1;
	build(k<<1,l,mid);build(k<<1|1,mid+1,r);
	sum[k]=sum[k<<1]+sum[k<<1|1];sum[k]%=mod;
}
void change(int k,int l,int r,int x,int y,int z){
	if(x<=l && r<=y){
		sum[k]+=z*(r-l+1);
		sum[k]%=mod;
		lazy[k]+=z;
		lazy[k]%=mod;
		return;
	}
	int mid=l+r>>1;
	pushdown(k,l,r,mid);
	if(x<=mid) change(k<<1,l,mid,x,y,z);
	if(mid<y) change(k<<1|1,mid+1,r,x,y,z);
	sum[k]=sum[k<<1]+sum[k<<1|1];sum[k]%=mod;
}
int query(int k,int l,int r,int x,int y){
	if(x<=l && r<=y) return sum[k];
	int mid=l+r>>1,res=0;
	pushdown(k,l,r,mid);
	if(x<=mid) res=query(k<<1,l,mid,x,y);
	if(mid<y) res+=query(k<<1|1,mid+1,r,x,y);
	return res%mod;
}
//树链剖分
void change_chain(int x,int y,int z){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);//取开端深度较大的
		change(1,1,n,in[top[x]],in[x],z);//修改开端到此点的重链区间
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	change(1,1,n,in[x],in[y],z);//特殊修改 x 和 y 间的重链区间
}
int query_chain(int x,int y){
	int ans=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);//取开端深度较大的
		ans+=query(1,1,n,in[top[x]],in[x]);//计算开端到此点的重链区间
		ans%=mod;
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	return (ans+query(1,1,n,in[x],in[y]))%mod;//特殊计算 x 和 y 间的重链区间
}
signed main(){
	cin>>n>>m>>root>>mod;
	for(int i=1;i<=n;i++) scanf("%lld",&a[i]);
	for(int i=1;i<n;i++){
		int u,v;
		scanf("%lld%lld",&u,&v);
		add(u,v);add(v,u);
	}
	dfs(root,0);
	dfs2(root,0,root);
	build(1,1,n);
	while(m--){
		int op,x,y,z;
		scanf("%lld%lld",&op,&x);
		if(op==1){
			scanf("%lld%lld",&y,&z);
			change_chain(x,y,z%mod);//链
		}
		else if(op==2){
			scanf("%lld",&y);
			printf("%lld\n",query_chain(x,y));//链
		}
		else if(op==3){
			scanf("%lld",&y);
			change(1,1,n,in[x],in[x]+size[x]-1,y%mod);//子树
		}
		else printf("%lld\n",query(1,1,n,in[x],in[x]+size[x]-1));//子树
	}
	return 0;
}
```
