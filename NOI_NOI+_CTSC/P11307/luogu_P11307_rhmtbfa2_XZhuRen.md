## 观前提示

本篇题解为乱搞做法，但实际跑得很快。

## 考虑传统 Prim 算法

传统的 Prim 算法在于，不断找到不在当前集中的点加入点集，统计答案。

根据 Prim 算法，我们把边拆成两条有向边，本题中即单点到区间和区间到单点。

对于第一种边非常容易统计。每次找到新的单点时，把这个单点对应的区间取更小即可。

本题中即线段树维护一个没有被访问过的区间最近距离，时间复杂度是 $\mathcal{O}(\log n)$ 级别的。

对于第二种边，首先想到用线段树优化建图，每次单点查询一下这个点向上的所有区间向其他单点的连边。更新同上。

分析易得这一部分的时间复杂度是 $\mathcal{O}(n^2\log^2n)$ 级别的，无法通过本题。

## 优化

我们尝试优化第二种边。

依然使用线段树优化建图。

考虑到对于一个点，当前的贡献仅有可能是由目前已经在集合中所有点的最小值贡献的。

所以在线段树建图上每个区间记录最小 $p$ 值，只有当当前 $p$ 小于区间 $p$ 的时候才更新。

复杂度 $\mathcal{O}(n^2\log^2n)$。

其实这个复杂度在于你每次找的都是和当前块连通的最小点，所以跑的很快，近似于 $\mathcal{O}(n\log^2n)$。

## 代码

码风很蓝。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll1;
const ll1 inf=1e9+7;
const int N=1e5+5;
struct edge{
	int lt,rt;
	ll1 w;
};
int n;
int m;
ll1 p[N];
//维护区间最小值
//Prim最小生成树（线段树优化）
struct Node{//线段树找最近点
	int l,r;
	ll1 mnp;int mnpoint;
	ll1 mn;int mnr;//最小点
	ll1 mne;//标记，最小加权边
}t[N*4];
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
/*
//要维护（点权+加权）最小
//每次区间覆盖操作都是整个的，所以对于修改，
//直接记录区间最小点权
//维护最小和，和上一个做对比就行，所以不用记最小加权
//下传标记可以直接维护加权min
*/
void pushup(int o){
	if(t[ls].mnp<t[rs].mnp)t[o].mnp=t[ls].mnp,t[o].mnpoint=t[ls].mnpoint;
	else t[o].mnp=t[rs].mnp,t[o].mnpoint=t[rs].mnpoint;
	if(t[ls].mn<t[rs].mn)t[o].mn=t[ls].mn,t[o].mnr=t[ls].mnr;
	else t[o].mn=t[rs].mn,t[o].mnr=t[rs].mnr;
}
void update(int o,ll1 w){
	t[o].mne=min(t[o].mne,w);
	ll1 tres=w+t[o].mnp;
	if(tres<t[o].mn)t[o].mn=tres,t[o].mnr=t[o].mnpoint;
}
void pushdown(int o){
	if(t[o].mne==inf)return;
	update(ls,t[o].mne);
	update(rs,t[o].mne);
	t[o].mne=inf;
}
void del(int o,int pos){//使x点失效
	int l=t[o].l,r=t[o].r;
	if(l==r){
		t[o].mnp=inf,t[o].mn=inf;
		return;
	}
	pushdown(o);
	if(pos<=mid)del(ls,pos);
	else del(rs,pos);
	pushup(o);
}
void modify(int o,int lt,int rt,ll1 w){
	int l=t[o].l,r=t[o].r;
	if(l>=lt&&r<=rt){
		update(o,w);
		return;
	}
	pushdown(o);
	if(lt<=mid)modify(ls,lt,rt,w);
	if(rt>mid)modify(rs,lt,rt,w);
	pushup(o);
}
struct Point{
	int l,r;
	int minn;
	vector<edge>E;
}seg[N*4];
void build(int o,int l,int r){
	seg[o].l=l,seg[o].r=r;
	seg[o].E.clear();seg[o].minn=inf;
	t[o]=(Node){l,r,inf,l,inf,inf,inf};
	if(l==r){t[o].mnp=p[l];return;}
	build(ls,l,mid);build(rs,mid+1,r);
	pushup(o);
}
vector<edge>Edges[N];
void ins(int o,int u,int lt,int rt,ll1 w){
	int l=seg[o].l,r=seg[o].r;
	if(l>=lt&&r<=rt){
		seg[o].E.push_back((edge){u,u,w});
		return;
	}
	if(lt<=mid)ins(ls,u,lt,rt,w);
	if(rt>mid)ins(rs,u,lt,rt,w);
}

vector<edge>::iterator pos1;
void query(int o,int pos,ll1 w){
	int l=seg[o].l,r=seg[o].r;
	if(!seg[o].E.empty()){
		if(w<seg[o].minn){
			for(pos1=seg[o].E.begin();pos1!=seg[o].E.end();pos1++)
				modify(1,pos1->lt,pos1->rt,w);
			seg[o].minn=w;
		}
	}
	if(l==r)return;
	if(pos<=mid)query(ls,pos,w);
	else query(rs,pos,w);
}
void init(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%lld",&p[i]);
	int u,l,r;
	build(1,1,n);
	while(m--){
		scanf("%d%d%d",&u,&l,&r);
		ins(1,u,l,r,p[u]);
		Edges[u].push_back((edge){l,r,p[u]});
	}
}
ll1 ans=0;
void Prim(){
	del(1,1);
	query(1,1,p[1]);
	for(pos1=Edges[1].begin();pos1!=Edges[1].end();pos1++)modify(1,pos1->lt,pos1->rt,pos1->w);
	int u;ans=0;
	for(int i=1;i<n;i++){
		u=t[1].mnr;
		ans+=t[1].mn;
		query(1,u,p[u]);
		del(1,u);
		if(!Edges[u].empty()){
			for(pos1=Edges[u].begin();pos1!=Edges[u].end();pos1++)
				modify(1,pos1->lt,pos1->rt,pos1->w);
		}
	}
}

void work(){
	Prim();
	printf("%lld",ans);
}
int main(){
	init();
	work();
	return 0;
}
```
