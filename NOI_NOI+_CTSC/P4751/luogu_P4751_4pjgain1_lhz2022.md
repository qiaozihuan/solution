一种基于**线段树**的严格 $O(m \log n)$ 的**重链剖分**做法。

原理见[这篇文章](https://www.luogu.com.cn/article/js2d2tt3)。

新科技。

首先我先讲一个一个**标准的**，支持树上**某一条路径的修改和查询的**的优化方案，然后再说这一题。

首先我们要做两个优化，第一个优化是为每一条重链单独开一条线段树，第二个优化是换一种神秘的方式划分线段树。

首先定义一个节点的权值 $w(u)=size(u)$，已自己为根的子树大小。

实际上这个权值可以取很多不同的值，例如 $w(u)=size(u)-size(hson(u))$，即所有轻儿子的权值和加上自己本身的权值，也是可以的。后者的常数似乎更小（虽然实测差别不大？）**本文的复杂度证明以前者为准，但是代码中实现的是后者。**

然后线段树需要尽量平均划分，使得前半和后半的 $w(u)$ 的和尽量相等，即找到第一个 $mid$ 满足：

$$
\sum_{i=L}^{mid} w(i) \ge \frac{1}{2}\sum_{i=L}^{R} w(i)
$$

若 $mid=R$, 则定义 $mid=R-1$。

这样就可以使得单次操作复杂度降低至 $O(\log n)$

为什么这样是对的？首先有一条引理：

> #### 引理 1
>
> 从上往下走的时候，最多 $O(1)$ 次就能使得当前的权值减半。
>
> #### 证明
>
> 由于我们找的分割点是第一个大于等于一半的节点，则跳右儿子的时候，权值至少减半。
> 当我们连续两次跳左儿子，由于分割点是第一个 $mid$ 满足 $\sum_{i=L}^{mid} w(i) \ge \frac{1}{2}\sum_{i=L}^{R} w(i)$，则左儿子的 $mid$ 最多是当前节点的 $mid-1$。而我们有 $\sum_{i=L}^{mid-1} w(i) < \frac{1}{2}\sum_{i=L}^{R} w(i)$。所以，连续跳两次的时候左儿子的时候，这两次的右儿子的权值和一定大于等于一开始权值和的一半，故权值减半。

此外，还有一个推论：

> #### 引理 2
>
> 从某个节点 $u$ 走到某个节点 $v$ 需要的步数为 $O(\log \frac{w(u)}{w(v)})$。
>
> #### 证明
>
> 考虑现在的权值为 $w(u)$，则只需 $O(1)$ 次的往下跳即可减少即可使这个子树的权值变为 $\frac{w(u)}{2}$，故最多需要 $O(\log \frac{w(u)}{w(v)})$ 次跳跃。

综上，我们可以知道树高是多少：

> #### 引理 3
>
> 树高是 $O(\log w)=O(\log n)$ 级别的。
>
> #### 证明
>
> 对于一个权值为 $W$ 的根，到任意一个叶子节点 $u$，所需要的条约次数是 $O(\log \frac{W}{w(u)})$。由于 $w(u)=1$，则树高为 $O(\log W)$。
>
> 由于 $w(x)$ 的定义，所有的 $w(x)$ 相加最多是 $O(n^2)$ 级别，$O(\log n^2)=O(2 \log n)=O(\log n)$。

类似于线段树的证明方法，我们可以证明得到树上任意一条询问区间可以拆成不超过 $2 \times h -1$ 条区间，其中 $h$ 是树高，得到这样的时间复杂度也是 $O(\log n)$ 的。

考虑一次路径操作，例如对于 $u$ 到 $v$ 的路径上的数全部加上 $w$。由于修改，查询等操作复杂度相等，一并分析。单点修改的操作弱于路径操作，时间复杂度不高于这个操作。

首先考虑一次操作中可能出现哪些情况？

1. 查询某一条链上的一段区间
2. 查询某一条链上的一个前缀

由于第一种只会发生一次，复杂度为 $O(\log n)$，现在只讨论第二种。

假设每一次我们都要查询链顶元素为 $u$ 的那条链中，$[1,x]$ 的答案，那么根据**引理 2**，时间复杂度是 $O(\log \frac{w(u)}{w(x)})$。

先转化一下操作，转化为一个一段区间加上挂在这个区间两端的若干个链的前缀和的查询。

那么挂在一个端点上的所有查询的时间复杂度为：

即

$$
\begin{aligned}
O(\sum_i \log \frac{size(top(i))}{size(bot(i))}) &= O(\sum_i \log \frac{size(top(i))}{size(fa(top(i+1))})\\&= O(\log \frac{size(top(1))}{size(fa(top(2)))} \frac{size(top(2))}{size(fa(top(3)))} \dots) \\

&\ge O( \log \frac{size(top(1))}{size(top(2))} \frac{size(top(2))}{size(top(3))}) \dots \\

&=O( \log \frac{size(top(1))}{size(top(k))} )

\end{aligned}
$$

由于 $size(top(1))) \le n, size(top(k))\ge 1$，可以分析出挂在一个端点上的所有操作的时间复杂度是 $O(\log \frac{size(top(1))}{size(top(k))}) =O(\log n)$。由于这样的操作最多在两个端点处进行，单次操作的总时间复杂度就是 $O(\log n)$ 的了。

然后再考虑本题的做法，和削弱版一致，都是考虑维护线段树维护转移矩阵。与标准的树刨不同，这里只需要单点修改，然后更新从这个点出发往上跳链，一直更新到根。显然这个操作的复杂度相当于更新一条从根开始往下的链。

代码方面，用动态开点线段树维护矩阵乘法。在标准的树刨里面很多数组都用不到了，例如记录 dfs 序的数组。

取而代之的，是开 `vector` 记录每一条重链。简单维护一下就做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define debug() cerr<<"I Will AK\n"
#define N 1000007
#define M 107
#define INF 1000000000
struct matrix{//记得初始化
	int a[2][2];
	matrix operator *(const matrix &b) const {
		matrix r;
		r.a[0][0]=max(a[0][0]+b.a[0][0],a[0][1]+b.a[1][0]);
		r.a[0][1]=max(a[0][0]+b.a[0][1],a[0][1]+b.a[1][1]);
		r.a[1][0]=max(a[1][0]+b.a[0][0],a[1][1]+b.a[1][0]);
		r.a[1][1]=max(a[1][0]+b.a[0][1],a[1][1]+b.a[1][1]);
		return r;
	}
}p[N];
struct node{
	matrix mat;
	int ls,rs,fa;
}tr[N<<2];
int totseg;
int n,m;
vector<int> g[N];
vector<int> chain[N];

int fa[N];
int dp[N][2];
int dis[N];
int top[N];
int sz[N];
int a[N];
int son[N];

int lightsz[N];
int pos[N];//当前的位置
int rtchain[N],ctot;
int cid[N];
int leafnode[N];//在树中的编号
void dfs1(int x,int f){
	sz[x]=1;
	dp[x][1]=a[x];
	fa[x]=f;
	int mx=0;
	for(auto v:g[x]){
		if(v!=f){
			dis[v]=dis[x]+1;
			dfs1(v,x);
			sz[x]+=sz[v];
			if(sz[v]>mx){
				mx=sz[v];
				son[x]=v;
			}
			dp[x][1]+=dp[v][0];
			dp[x][0]+=max(dp[v][0],dp[v][1]);
		}
	}
	if(son[x]) lightsz[x]=sz[x]-sz[son[x]];
} 

void dfs2(int x,int f,int t){
	top[x]=t;
	cid[x]=ctot;
	pos[x]=chain[cid[x]].size();
	chain[cid[x]].push_back(x);
	p[x]={0,0,a[x],-INF};
	if(son[x]){
		dfs2(son[x],x,t);
	}
	for(auto v:g[x]){
		if(v!=f&&v!=son[x]){
			++ctot;
			dfs2(v,x,v);
			p[x].a[0][0]+=max(dp[v][0],dp[v][1]);
			p[x].a[0][1]=p[x].a[0][0];
			p[x].a[1][0]+=dp[v][0];
		}
	}
}

void push_up(int rt){
	tr[rt].mat=tr[rt<<1].mat*tr[rt<<1|1].mat;
}

matrix query(int rt,int l,int r,int ql,int qr){
	if(ql<=l&&qr>=r) return tr[rt].mat;
	int mid=(l+r)>>1;
	if(qr<=mid)	return query(rt<<1,l,mid,ql,qr);
	if(ql>mid) return query((rt<<1)|1,mid+1,r,ql,qr);
	return query(rt<<1,l,mid,ql,qr)*query((rt<<1)|1,mid+1,r,ql,qr);
}

void update_one(int u){
	int x=leafnode[u];
	tr[x].mat=p[u];
	x=tr[x].fa;
	while(x){
		tr[x].mat=tr[tr[x].ls].mat*tr[tr[x].rs].mat;
		x=tr[x].fa;
	}
}


void build(int &rt,int l,int r,vector<int> &w){
	rt=++totseg;
	tr[rt].ls=tr[rt].rs=tr[rt].fa=0;
	if(l==r){
		int u=w[l];
		leafnode[u]=rt;
		tr[rt].mat=p[u];
		return;
	}
	int tot=0;
	for(int i=l;i<=r;++i){
		tot+=lightsz[w[i]];
	}
	int mid=l;
	int cnt=0;
	for(int i=l;i<=r;++i){
		cnt+=lightsz[w[i]];
		if(cnt*2>=tot){
			mid=i;
			break;
		}
	}
	if(mid==r) --mid;
	build(tr[rt].ls,l,mid,w);
	build(tr[rt].rs,mid+1,r,w);
	if(tr[rt].ls) tr[tr[rt].ls].fa=rt;
	if(tr[rt].rs) tr[tr[rt].rs].fa=rt;
	tr[rt].mat=tr[tr[rt].ls].mat*tr[tr[rt].rs].mat;
}
void update(int u,int w){
	p[u].a[1][0]+=w-a[u];
	a[u]=w;
	matrix bef,aft;
	while(u!=0){
		bef=tr[rtchain[cid[u]]].mat;//
		update_one(u);
		aft=tr[rtchain[cid[u]]].mat;
		u=fa[top[u]];
		if(u==0) break;
		p[u].a[0][0]+=max(aft.a[0][0],aft.a[1][0])-max(bef.a[0][0],bef.a[1][0]);
		p[u].a[0][1]=p[u].a[0][0];
		p[u].a[1][0]+=aft.a[0][0]-bef.a[0][0];
	}
}


signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		cin>>a[i];
	}
	for(int i=1;i<n;++i){
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	dfs1(1,0);
	dfs2(1,0,1);
	for(int i=0;i<=ctot;++i){
		int rt=0;
		build(rt,0,chain[i].size()-1,chain[i]);
		rtchain[i]=rt;
	}
	int lstans=0;
	while(m--){
		int u,w;
		cin>>u>>w;
		u^=lstans;
		update(u,w);
		matrix ans=tr[rtchain[cid[1]]].mat;
		cout<<(lstans=max(ans.a[0][0],ans.a[1][0]))<<'\n';
	}
	return 0;
}
```

这里已经可以通过了，但是发现跑得有点慢？考虑一下优化。

首先，可以把矩阵乘法给展开（虽然这里依旧展开了）。

然后考虑使用链式前向星存图和所有重链，加上适量的 `inline`。

加上快读快输，最后加入几个玄学优化即可卡到[最优解 rk 2](https://www.luogu.com.cn/record/295292503)。
