观察到题目中存在点和区间之间建边，自然而然地想到使用线段树优化建图（[不会线段树优化建图的右转板题](https://www.luogu.com.cn/problem/CF786B)）。此处需要注意到的是买一张票可以前往多个地点，因此我们对每张票额外建一个虚点，在虚点和站点之间建权值为票价 $w$ 的边，区间和虚点之间连权值为 $0$ 的边。

剩下的部分就是最短路了。由于要记录 $1 \sim n$ 每一个点的答案，我们考虑到建反边，即区间向虚点建边，虚点向站点建边。
而本题与众不同的是有两个原点，我们需要的答案是两个原点出发经过的路径的总和的最小值（重复的只算一遍）。

对于解决这一问题，我们可以将两遍最短路的答案相加后，再保留原图地对每个节点进行一次更新、跑dijk。这样不但解决了重复路径的问题，也更新了同时接上两个原点的最短路。

下面线段树建图是写完板题后直接复制的，$fl$ 决定建正边还是反边。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5;
int h[N*12],cnte;
struct E{int t,nxt,w;}e[N*80];
void add(int u,int v,int w){
	e[++cnte].t=v;
	e[cnte].nxt=h[u];
	e[cnte].w=w;
	h[u]=cnte;
}
int n,m,base,s;
int pos[N],d[N*12],vis[N*12],dis[N*12];
struct SegT{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mid (pl+pr>>1)
	void build(int pl,int pr,int p){
		if(pl==pr) return pos[pl]=p,add(p+base,p,0),add(p,p+base,0);
		build(pl,mid,ls);build(mid+1,pr,rs);
		add(p,rs,0),add(p,ls,0);
		add(base+ls,base+p,0),add(base+rs,base+p,0);
	}
	void link(int u,int l,int r,int pl,int pr,int p,int w,int fl){
//		cerr<<l<<' '<<r<<'\n';
		if(l<=pl&&r>=pr){
			if(fl) add(p+base,u,w);
			else add(u+base,p,w);
			return ;
		}
		if(l<=mid) link(u,l,r,pl,mid,ls,w,fl);
		if(r>mid) link(u,l,r,mid+1,pr,rs,w,fl);
	}
}st;
priority_queue<pair<int,int> >q;
void dijk(int s){
	if(s){
		for(int i=1;i<=base*2+m;i++) d[i]=1e18;
		d[s]=0;q.push({0,s});
	}
	else for(int i=1;i<=base*2+m;i++) q.push({-d[i],i});
	memset(vis,0,sizeof vis);
	while(!q.empty()){
		int u=q.top().second;q.pop();
		if(vis[u]) continue;
		vis[u]=1;
		for(int i=h[u];i;i=e[i].nxt){
			int v=e[i].t,w=e[i].w;
			if(d[u]+w<d[v]){
				d[v]=d[u]+w;
				q.push({-d[v],v});
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;base=4*n;
	//反向建边 1跑一遍 n跑一遍 合起来再跑一遍
	st.build(1,n,1);
	int fl,u,w,l,r;
	for(int i=1;i<=m;i++){
		cin>>u>>w>>l>>r;
		add(i+base*2,pos[u],w);
		st.link(i+base*2,l,r,1,n,1,0,1);
	}
	dijk(pos[1]);
	for(int i=1;i<=base*2+m;i++) dis[i]=d[i];
	memcpy(dis,d,sizeof dis);
	dijk(pos[n]);
	for(int i=1;i<=base*2+m;i++) d[i]+=dis[i];
	dijk(0);
	for(int i=1;i<=n;i++) 
		cout<<(d[pos[i]]>=1e18?-1:d[pos[i]])<<'\n';
	return 0;
}
```
