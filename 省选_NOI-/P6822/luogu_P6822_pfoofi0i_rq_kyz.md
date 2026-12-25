# 【题解】 P6822 [PA2012] Tax

### 传送门

[P6822 [PA2012] Tax](https://www.luogu.com.cn/problem/P6822)

---

### 题意

给出一个 $n$ 个点、$m$ 条边的无向图，经过一个点的代价是进入和离开这个点的两条边的边权的较大值，求从起点 $1$ 到终点 $n$ 的最小代价。起点的代价是离开起点的边的边权，终点的代价是进入终点的边的边权。

---

### 分析

直接进行 Dijkstra 实现起来很困难，我们可以考虑将边变为点、点变为边。

直接上构造：

1. 我们需要把无向边变为两条有向边。

2. 对于每个点进行考虑，如下图：

![](https://s11.ax1x.com/2024/01/21/pFVDWVS.png)

点 $u$ 有 $4$ 条边，分别连向 $v1$、$v2$、$v3$、$v4$，边权分别为 $w1$、$w2$、$w3$、$w4$。设 $w1\le w2\le w3\le w4$，我们将这 $4$ 条边拆分为 $8$ 个点，其中一条边被拆分为一个入度点和一个出度点。

接着，我们需要连边将他们连接起来。为了实现题目中取较大值的效果，连边方法如下图：

![](https://s11.ax1x.com/2024/01/21/pFVDI8s.png)

（后来才发现向上连的那些边没必要……）

我们发现，上面一排为入度点，下面一排为出度点。从任意一个入度点进入，到达任意一个出度点，其最短路的长度就为经过这个点的权值。而这一整块是由点 $u$ 变换得到的，我们将这些边称为点 $u$ 的**内部边**。

我们发现这样本质上是把一条边拆分为了 $4$ 个点。设边 $u-v$，我们在考虑点 $u$ 的内部边时会将边 $u-v$ 拆分为两个点，而在考虑点 $v$ 时又会拆分两次，所以一共拆分出了 $4$ 个点。只需要将 $u$ 中此边的出度连一条边指向 $v$ 的入度、$v$ 的出度连一条边指向 $u$ 的入度，全局上整个图就联通了。最后再建立一个超级源点与超级汇点，以方便计算答案（真正实现的时候也可以不建超级源点和超级汇点）。

这样我们就可以巧妙的将本题转化为一个普通的最短路问题（因为 $w1\le w2\le w3\le w4$，所以没有负边），可以直接使用 Dijkstra 算法即可求得答案。

---

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
struct s1{
	ll i,l;
};
vector<s1> a[100001];
bool cmp(s1 num1,s1 num2){
	return num1.l<num2.l;
}
struct s2{
	ll x,y,l;
}b[200001];
ll last[800001];
struct s3{
	ll t,to,l;
}nxet[2000001];
ll cd=0;
void lj(ll x,ll y,ll l){
	nxet[++cd].t=last[x];
	nxet[cd].to=y;
	nxet[cd].l=l;
	last[x]=cd;
}
ll dis[800001];
bool vis[800001];
struct s4{
	ll x,l;
}h[1800001];
ll len=1;
bool f(s4 num1,s4 num2){
	return num1.l>num2.l;
}
void dijkstra(ll s){
	memset(dis,0x3f,sizeof(dis));
	dis[s]=0;
	h[0]={s,0};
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
				h[len].x=y;
				h[len++].l=dis[y];
				push_heap(h,h+len,f);
			}
		}
	}
}
int main(){
	ll n,m;
	scanf("%lld%lld",&n,&m);
	for(ll i=1;i<=m;i++){
		scanf("%lld%lld%lld",&b[i].x,&b[i].y,&b[i].l);
		if(b[i].x>b[i].y)
			b[i].x^=b[i].y^=b[i].x^=b[i].y;
		a[b[i].x].push_back({i,b[i].l});//vector存图
		a[b[i].y].push_back({i,b[i].l});
	}
	for(ll i=1;i<=n;i++){//对于每个点，连接其内部边
		sort(a[i].begin(),a[i].end(),cmp);//对于与当前点直接连接的边，以边权从小到大排序，也就是为了满足上述过程中的w1<=w2这个条件
		ll y0;
		for(ll j=0;j<a[i].size();j++){
			ll x,y;
			if(b[a[i][j].i].x==i){
				x=4*a[i][j].i-3;
				y=4*a[i][j].i-2;
			} else {
				x=4*a[i][j].i-1;
				y=4*a[i][j].i;
			}
			if(j){
				lj(y0,y,a[i][j].l-a[i][j-1].l);
				lj(y,y0,0);
			}
			lj(x,y,a[i][j].l);
			y0=y;
		}
	}
	for(ll i=1;i<=m;i++){//全局上将每个点连接起来
		lj(4*i-2,4*i-1,0);
		lj(4*i,4*i-3,0);
	}
	dijkstra(4*a[1][0].i-3);//直接出发，不需要超级源点
	ll ans=0x3f3f3f3f3f3f3f3f;
	for(ll i=0;i<a[n].size();i++)//统计答案，省去超级汇点
		ans=min(ans,dis[4*a[n][i].i]);
	printf("%lld",ans);
    return 0;
}
```
