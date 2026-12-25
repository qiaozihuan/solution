# 【题解】 P6413 [COCI2008-2009#3] NAJKRACI

### 传送门

[P6413 [COCI2008-2009#3] NAJKRACI](https://www.luogu.com.cn/problem/P6413)

---

### 题意

有一个 $n$ 个点、$m$ 条边的有向图，对于每一条边，求出它被任意两点的最短路径经过的次数对 $10^9+7$ 取模的值。如果 $A,B$ 两点之间有多条最短路，每条最短路都要计算一遍。

---

### 分析

楼上很多大佬写的都是拓扑做法，今天来搞一个 DFS 做法。

本题的暴力做法为：从每个点出发跑 Dijkstra，时间复杂度 $O(n^2\log_2n)$。记节点 $x$ 到节点 $y$ 的最短路长度为 $dis_{x,y}$，方案数为 $cnt_{x,y}$。然后枚举一条边和两个点，设这条边为 $u\to v$，边权为 $len$，两个节点分别为 $st$ 和 $ed$，判断这两个节点的最短路有没有经过这条边，即 $dis_{st,u}+len+dis_{v,ed}$ 是否等于 $dis_{st,ed}$。如果相等，则 $ans_{u\to v}+=cnt_{st,u}\times cnt_{v,ed}$（因为最短路可能不止一条，所以需要记录 $cnt_{x,y}$，具体计算方法详见代码）；否则进行下一次循环。时间复杂度 $O(n^2m)$，总时间复杂度 $O(n^2m)$。

显然，本题 $O(n^2m)$ 的时间肯定会爆炸。但是我们注意到，跑 $n$ 遍 Dijkstra 的时间只有 $O(n^2\log_2n)\approx23739180$，所以预处理 $dis_{x,y}$ 和 $cnt_{x,y}$ 的过程可以不变，需要优化的只是记录答案。那么，到底哪些最短路才会经过我当前这条边呢？

如下图：

![](https://s11.ax1x.com/2023/12/25/piH6l1f.png)

这张图是从节点 $st$ 出发的 Dijkstra DAG 图。设 $v$ 后面的节点数量为 $son_{st,v}$，可以看到，从 $st$ 出发的最短路有 $cnt_{st,u}\times son_{st,v}$ 条是经过边 $u\to v$ 的。而怎么计算 $son_{st,x}$ 呢？我们可以先把这张 DAG 图记录下来，然后在上面跑 DFS，这样便可计算 $son_{st,x}$。当然，既然都跑 DFS 了，我们就不必再进行循环来更新每一条边，只需要在 DFS 的时候更新答案。

具体的，我们先循环 $st$。对于每一个 $st$，先跑一遍 Dijkstra，记录 $dis_{st,x}$ 和 $cnt_{st,x}$。接下来进行 DFS。当到达了点 $u$，我们首先判断是否已经遍历过。如果没有，则从这个点出发，循环它出度的每一条边（不需要再建一遍图，我们可以通过上面提到的判断条件来判断每一条边是否在 DAG 图中），然后更新每一条边被经过的次数，在循环时需要同时更新 $son_{st,u}$。

编码细节：因为从一个 $st$ 跑 Dijkstra 和 DFS 时与其他节点出发的 Dijkstra 和 DFS 没有关系，只是每条边的经过次数需要全局记录，所以 $dis_{st,x}$、$cnt_{st,x}$ 和 $son_{st,x}$ 全部只需要保留一维，即 $dis_x$、$cnt_x$ 和 $son_x$。

---

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll p=1e9+7;
ll a[5001];//全局记录每一条边的经过次数
ll last[1501];//链式前向星
struct s{
	ll t,to,l;
}nxet[5001];
ll cd=0;
void lj(ll x,ll y,ll l){
	nxet[++cd].t=last[x];
	nxet[cd].to=y;
	nxet[cd].l=l;
	last[x]=cd;
}
ll dis[1501];//Dijkstra
bool vis[1501];
ll cnt[1501];
struct s2{
	ll x,l;
}h[5001];
ll len=1;
bool f(s2 num1,s2 num2){
	return num1.l>num2.l;
}
void dijkstra(ll s){
	memset(dis,0x7f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	memset(cnt,0,sizeof(cnt));
	dis[s]=0;
	cnt[s]=1;
	h[0]={s,0};
	len=1;
	while(len){
		ll x=h[0].x;
		pop_heap(h,h+len,f);
		len--;
		if(vis[x])
			continue;
		vis[x]=1;
		for(ll j=last[x];j;j=nxet[j].t){
			ll y=nxet[j].to;
			if(dis[y]>dis[x]+nxet[j].l){
				dis[y]=dis[x]+nxet[j].l;
				cnt[y]=cnt[x];
				h[len].x=y;
				h[len++].l=dis[y];
				push_heap(h,h+len,f);
			}
			else if(dis[y]==dis[x]+nxet[j].l)
				cnt[y]+=cnt[x];
		}
	}
}
bool t[1501];//DFS
ll son[1501];
void dfs(ll x){
	if(t[x])
		return;
	t[x]=1;
	son[x]=1;
	for(ll j=last[x];j;j=nxet[j].t){
		ll y=nxet[j].to,l=nxet[j].l;
		if(dis[y]==dis[x]+l){
			dfs(y);
			a[j]=(a[j]+cnt[x]*son[y]%p)%p;
			son[x]+=son[y];
		}
	}
}
int main(){
	ll n,m;
	scanf("%lld%lld",&n,&m);
	for(ll i=1;i<=m;i++){
		ll x,y,l;
		scanf("%lld%lld%lld",&x,&y,&l);
		lj(x,y,l);
	}
	for(ll st=1;st<=n;st++){//循环以每一个节点为开始跑Dijkstra和DFS
		dijkstra(st);
		memset(t,0,sizeof(t));
		memset(son,0,sizeof(son));
		dfs(st);
	}
	for(ll i=1;i<=m;i++)
		printf("%lld\n",a[i]);
	return 0;
}
```

### 双倍经验

[P2505 [HAOI2012] 道路](https://www.luogu.com.cn/problem/P2505)。
