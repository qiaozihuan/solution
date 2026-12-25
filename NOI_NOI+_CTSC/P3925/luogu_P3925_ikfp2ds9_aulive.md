~~关于本人看了十多分钟才看懂题面这件事~~
## 线段树+树链剖分写法
#  题目分析
对于此题，我们有一个很显然的贪心思想：根据题目的描述我们很容易发现，队列中越靠前的数产生贡献的次数越多，在子树中按照节点的价值从大到小来安排队伍的先后顺序，令 $val_1\geq val_2\geq \dots\geq val_n$，  
则该子树的总贡献为 $val_1\times n+val_2\times (n-1)+\dots+val_{n-1}\times 2+val_n$， 
枚举所有子树相加得到答案。  
朴素写法复杂度为 $O(n^2\log n)$，期望 30 分。   
我们可以转变一下思路，求出每个点在所有子树中的总贡献，仿照上面的贪心思想，我们可以先处理码力值最大的点，而这个点只能对它到根节点路径上的子树产生贡献，如图：

 ![](https://cdn.luogu.com.cn/upload/pic/7980.png)
 
 那么我们可以一个列出表格来探讨一下 ~~（大眼观察法）~~ 　　
 
![](https://cdn.luogu.com.cn/upload/image_hosting/qtolszks.png)

#### （表格中表示的是操作节点是该根节点子树贡献的加权，粗体是对哪个子树产生了贡献）
可以发现对于每一个节点在操作后都会让该节点到根节点路径上的点的权值减一，那么我们就可以将问题转化成：
1. 给你一颗树,有如下两个操作；
2. 对于第一个操作：给定一个节点，求出这个节点到 1 的距离；
3. 对于第二个操作：给定一个节点，将这个节点到 1 的路径上的点权减一；
4. 最后的结果便是：每个点的码力值 $\times$ 出现次数 （ 即求出的距离 ）。  

算法复杂度为 $O(n \log^2 n)$，理论上可以 AC 本题。  
tips：不开 long long 见祖宗。

# 题目代码  

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
const int maxn=5e5;
int n,ys[maxn+5],dept[maxn+5],x,y,mem[maxn+5],top[maxn+5],fa[maxn+5],son[maxn+5],size[maxn+5],tot;
vector <int> rood[maxn+5];
struct node{
	int val,id;
}a[maxn+5];
int cmp(node a,node b){
	return a.val>b.val;
}
struct tr{
	int lef,rig,add,sum;
}tree[maxn<<2|1];
void dfs1(int now,int fat){
	fa[now]=fat;
	dept[now]=dept[fat]+1;
	size[now]=1;
	for(int i=0;i<rood[now].size();i++){
		int to=rood[now][i];
		if(to==fat)continue;
		dfs1(to,now);
		size[now]+=size[to];
		if(size[son[now]]<size[to]){
			son[now]=to;
		}
	}
}
void dfs2(int now,int topf){
	top[now]=topf;
	ys[now]=++tot;
	mem[ys[now]]=size[now];
	if(!son[now])return;
	dfs2(son[now],topf);
	for(int i=0;i<rood[now].size();i++){
		int to=rood[now][i];
		if(top[to])continue;
		dfs2(to,to);
	}
}//树剖部分
void pushup(int now){
	tree[now].sum=tree[now<<1].sum+tree[now<<1|1].sum;
}
void build(int now,int lef,int rig){
	tree[now].lef=lef,tree[now].rig=rig;
	if(lef==rig){
		tree[now].sum=mem[lef];
		return;
	}
	int mid=lef+rig>>1;
	build(now<<1,lef,mid);
	build(now<<1|1,mid+1,rig);
	pushup(now);
}
void pushdown(int now){
	if(tree[now].add){
		tree[now<<1].add+=tree[now].add;
		tree[now<<1|1].add+=tree[now].add;
		tree[now<<1].sum=tree[now<<1].sum+(tree[now<<1].rig-tree[now<<1].lef+1)*tree[now].add;
		tree[now<<1].sum%=mod;
		tree[now<<1|1].sum=tree[now<<1|1].sum+(tree[now<<1|1].rig-tree[now<<1|1].lef+1)*tree[now].add;
		tree[now<<1|1].sum%=mod;
		tree[now].add=0;
	}
}
void modify(int now,int lef,int rig,int add){
	if(lef<=tree[now].lef&&tree[now].rig<=rig){
		tree[now].add+=add;
		tree[now].sum+=add*(tree[now].rig-tree[now].lef+1)%mod;
		tree[now].add%=mod;
		tree[now].sum%=mod;
		return;
	}
	pushdown(now);
	int mid=tree[now].lef+tree[now].rig>>1;
	if(lef<=mid){
		modify(now<<1,lef,rig,add);
	}
	if(mid<rig){
		modify(now<<1|1,lef,rig,add);
	}
	pushup(now);
}
int query(int now,int lef,int rig){
	if(lef<=tree[now].lef&&tree[now].rig<=rig){
		return tree[now].sum;
	}	
	pushdown(now);
	int mid=tree[now].lef+tree[now].rig>>1;
	int res=0;
	if(lef<=mid){
		res+=query(now<<1,lef,rig);
	}
	if(mid<rig){
		res+=query(now<<1|1,lef,rig);
	}
	return res%mod;
}//线段树
int tree_query(int x,int y){
	int res=0;
	while(top[x]!=top[y]){
		if(dept[top[x]]<dept[top[y]])swap(x,y);
		res+=query(1,ys[top[x]],ys[x]);
		res%=mod;
		x=fa[top[x]];
	}
	if(dept[x]>dept[y])swap(x,y);
	res+=query(1,ys[x],ys[y]);
	return res%mod;
}
void tree_modify(int x,int y,int add){
	while(top[x]!=top[y]){
		if(dept[top[x]]<dept[top[y]])swap(x,y);
		modify(1,ys[top[x]],ys[x],add);
		x=fa[top[x]];
	}
	if(dept[x]>dept[y])swap(x,y);
	modify(1,ys[x],ys[y],add);
}
signed main(){
	cin>>n;
	for(int i=1;i<n;i++){
		cin>>x>>y;
		rood[x].push_back(y);
		rood[y].push_back(x);
	}
	for(int i=1;i<=n;i++){
		cin>>a[i].val;
		a[i].id=i;
	}
	sort(a+1,a+1+n,cmp);
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	int ans=0;
	for(int i=1;i<=n;i++){
		ans+=tree_query(a[i].id,1)*a[i].val;//求出每个节点的总贡献
		ans%=mod;//注意取模
		tree_modify(a[i].id,1,-1);//给到根节点路径上的权值减一
	}
	cout<<ans;
	return 0;
}
```
