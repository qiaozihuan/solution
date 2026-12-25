## 题目大意

定义一棵树的生成图为一个完全图，图上两点间边的边权为这两点在原树上的路径长度。

给出一棵动态变化的树，每次会插入一个叶子节点，要求实时维护这棵树生成图的最大生成树边权之和。

## 分析

刚看到时一头雾水，又求生成图又求生成树的，树还是动态的，不知道从何下手。

但很快就发现，既然要求最大生成树，则生成图中最长的一条边一定会被选到，而最长边对应的就是原树中的最长路径，也就是树的直径，由此我们推测这道题要用树的直径解决。

但这样还是有一个问题，我们只是求出了最长路径，而题目要求出生成树的边权和，难道我们要继续找次长路径？显然不可行。

注意到如果我们给一棵树规定了根，那么就可以确定每个节点的父亲，我们考虑最终生成树中每个点与其父亲间的连边，如果想让这条边尽可能地大，这个点的父亲就要在原树中距离这个点尽可能远，根据树的直径的性质，这个节点的父亲就一定是树的直径的两个端点之一。

那么这样的生成树一定可以被构造出来出来吗？答案是肯定的，容易发现，最终的生成树可以被分成两部分，每部分都是直径的其中一个端点与连向它的节点，这两部分通过两个直径之间的连边来连通。

这么说可能有点抽象，假设直径的两个端点为 $s$、$t$，最终的生成树就会长这样子。

![](https://cdn.luogu.com.cn/upload/image_hosting/pycokidc.png)

我们假设原树的直径为 $d$，于是我们就把原问题转换成了这样一个问题，求：

$\sum\limits_{u\in tree}\max\big(dis(u,s), dis(u,t)\big)-d$

之所以要减去 $d$，是因为当 $u$ 为直径的两个端点时，直径 $d$ 会被计算两次，因此需要减去一次。

然而，我们发现由于这个表达式带个 $\max$，很难维护，因此我们考虑继续化简。

我们假设直径的中点为 $mid$，很容易发现任意一个节点到离它最远的一个直径端点的路径上一定会经过中点 $mid$，否则另一个直径端点就会离它更远。

于是我们就把一个节点到离它最远的一个直径端点的路径拆分成了两条路径：从该节点到直径中点的路径和从直径中点到直径端点的路径，就像这样。**（蓝色的是从该节点到直径中点的路径，红色的是从直径中点到直径端点的路径）**

![](https://cdn.luogu.com.cn/upload/image_hosting/m7bsn2hl.png)

于是我们可以把刚才的表达式再次化简：

$\sum\limits_{u\in tree}\big(dis(u,mid)+\frac{d}{2}\big)-d$

由于 $\frac{d}{2}$ 是常数，再设树中有 $cnt$ 个节点，表达式就变为：

$\sum\limits_{u\in tree}dis(u,mid)+\frac{d}{2} \cdot cnt-d$

这样就好处理了，不过还是有个问题，就是直径的中点不一定在点上，而是在边上，这种情况，我们只要建立“虚点”就行了，“虚点”就是表示边的点，我们在插入一条边时不直接插入，而是创建一个“虚点”，并将“虚点”与原先要连接的两个点连边，这样后面计算时忽略“虚点”，再将结果除以 2 就行了。

我们先把完整的树建出来，使用倍增，记录每个节点 $u$ 往上跳 $2^i$ 层所到达的节点，以支持两个操作：

- 求两个节点的 LCA。
- 求某个节点的 k 级祖先。

这两个操作的作用在于求出两点间路径的长度和直径的中点坐标。

我们把先最开始的 $mid$ 求出来，在加入新的节点 $u$ 时，树的直径会变化，但可以发现的是新的直径端点 $s'$、$t'$ 一定是 $s$、$t$、$u$ 中的两个，因此我们求出它们三个之中两两之间的距离取最大的就可以了，在知道了新的直径端点后，我们就也能维护直径中点了。

接着我们回到刚刚那个表达式，由于后面一项 $\frac{d}{2}\cdot cnt-d$ 可以直接求出，因此我们只需要关心前一项 $\sum\limits_{u\in tree}dis(u,mid)$ 怎么求就好了。

我们设 $size_u$ 表示以 $u$ 为根的子树中的节点个数，考虑 $mid$ 移动时 $\sum\limits_{u\in tree}dis(u,mid)$ 会如何变化，容易发现 $mid'$ 相比于 $mid$ 最多只会移动一个位置，因此我们分为两种情况讨论。

- 当 $mid'$ 是 $mid$ 的子节点时，说明 $mid$ 往下移了一节点，对于 $u\in subtree_{mid'}$，$dis(u,mid)$ 会减少 $1$，对于 $u\notin subtree_{mid'}$，$dis(u,mid)$ 会增加 $1$，因此总的 $\sum\limits_{u\in tree}dis(u,mid)$ 会增加 $(size_1-size_{mid'})-size_{mid'}$，也就是增加 $size_1-2\cdot size_{mid'}$。
- 当 $mid$ 是 $mid'$ 的子节点时，跟刚才那种是差不多的，这里就不推了。

现在算法已经基本完善，还剩下最后一个问题，就是如何实时计算 $size_u$？

我们给每个节点设置权值，当前已经被加入的节点权值设为 $1$，还未加入的节点和“虚点”的权值设为 $0$，然后在完整的树上跑一遍 dfs 序，就变成了单点修改和区间查询，用树状数组维护就行了。

## 代码

有些复杂，但逻辑比较清晰。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
int n,m,x,y,s,t,d,mid,ans,cnt,dep[N],got[N][25],dfn[N],dfn2[N],node_cnt;
struct stu{
	int v,next;
}side[N<<1];
int ide,head[N];
void insert(int x,int y){
	ide++;
	side[ide].v=y;
	side[ide].next=head[x];
	head[x]=ide;//链式前向星 
}
void dfs(int u,int f){
	//计算倍增数组和dfs序 
	dfn[u]=++node_cnt;
	dep[u]=dep[f]+1;
	got[u][0]=f;
	for(int i=1;i<=20;i++)
		got[u][i]=got[got[u][i-1]][i-1];
	for(int i=head[u];i;i=side[i].next){
		int v=side[i].v;
		if(v!=f)dfs(v,u);
	}
	dfn2[u]=node_cnt;
}
void dfs1(int u,int f){
	//两次dfs求直径 
	dep[u]=dep[f]+1;
	if(dep[u]>dep[s])s=u;
	for(int i=head[u];i;i=side[i].next){
		int v=side[i].v;
		if(v!=f)dfs1(v,u);
	}
}
int jump(int x,int y){
	//x的y级祖先 
	for(int i=20;i>=0;i--)
	{
		if((1<<i)<=y){
			y-=(1<<i);
			x=got[x][i];
		}
	}
	return x;
}
int lca(int x,int y){ 
	if(dep[x]<dep[y])swap(x,y);
	for(int i=20;i>=0;i--)
		if(dep[x]-dep[y]>=(1<<i))x=got[x][i];
	if(x==y)return x;
	for(int i=20;i>=0;i--)
		if(got[x][i]!=got[y][i]){
			x=got[x][i];
			y=got[y][i];
		}
	return got[x][0];
}
int tree[N];
int lowbit(int x){
	return x&(-x);
}
void add(int x,int d){
	x=dfn[x];//这个是为了外面调用方便 
	while(x<=cnt){
		tree[x]+=d;
		x+=lowbit(x);
	}
}
int sum(int x){
	int s=0;
	while(x){
		s+=tree[x];
		x-=lowbit(x);
	}
	return s;
}
//树状数组 
int query(int x){
	return sum(dfn2[x])-sum(dfn[x]-1);
}//查询子树节点个数 
int Len(int x,int y){
	int LCA=lca(x,y);
	return dep[x]+dep[y]-2*dep[LCA];
}//两点间的路径长度 
int mi(int s,int t,int len){
	if(dep[s]<dep[t])swap(s,t);
	return jump(s,len/2);
}//求直径中点 
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	cnt=n+m;
	for(int i=1;i<n;i++)
	{
		cin>>x>>y;
		cnt++;
		insert(x,cnt);
		insert(cnt,x);
		insert(y,cnt);
		insert(cnt,y);
	}
	dfs1(1,0);
	t=s;
	dfs1(t,0);
	for(int i=1;i<=m;i++){
		cin>>x;
		cnt++;
		insert(x,cnt);
		insert(cnt,x);
		insert(i+n,cnt);
		insert(cnt,i+n);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)
		add(i,1);
	d=Len(s,t);
	mid=mi(s,t,d);
	for(int i=1;i<=n;i++)
		ans+=Len(mid,i);
	cout<<(ans+d*n/2-d)/2<<"\n";
	for(int i=n+1;i<=n+m;i++)
	{
		int p1=Len(i,s),p2=Len(i,t);
		if(p1>p2){
			if(p1>d){
				d=p1;
				t=i;
			}
		}else{
			if(p2>d){
				d=p2;
				s=i;
			}
		}//更新直径信息 
		int new_mid=mi(s,t,d);
		if(dep[new_mid]>dep[mid]){
			ans+=query(1)-2*query(new_mid);
		}else if(dep[new_mid]<dep[mid]){
			ans+=2*query(mid)-query(1);
		}
		mid=new_mid;
		ans+=Len(mid,i);//加上新节点与mid的距离
		cout<<(ans+d*i/2-d)/2<<"\n";
		add(i,1);
	}
	return 0;
}
```
