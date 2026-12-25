# 【题解】 P5025 [SNOI2017] 炸弹

### 传送门

[P5025 [SNOI2017] 炸弹](https://www.luogu.com.cn/problem/P5025)

---

### 题意

有 $n$ 个炸弹分布在数轴上，每一个的坐标为 $x_i$，爆炸半径为 $r_i$，如果炸弹 $i$ 与炸弹 $j$ 满足 $x_i-r_i\le x_j\le x_i+r_i$，这时如果引爆 $i$，$j$ 也会跟着被引爆。问先引爆每一个炸弹会被引爆的总炸弹数，每个询问独立。

---

### 分析

首先，我们发现每个炸弹可以引爆的炸弹编号是一段连续的区间，也就是说，如果把引爆关系转变为边，则每个炸弹会指向一段区间（中的所有炸弹）。所以可以使用线段树优化建图。

以样例一为例，如下图：

![](https://s11.ax1x.com/2024/02/01/pFMoxKA.png)

我们先把线段树建出来，对于单个炸弹（即只表示一个炸弹的叶子节点），我们连出一些边，指向它炸一次可以炸到的范围，如下图：

![](https://s11.ax1x.com/2024/02/01/pFMTSbt.png)

这个图就是线段树优化建图后的样子了，但由于更新方向是相反的，所以我们需要建反图：

![](https://s11.ax1x.com/2024/02/01/pFMTP58.png)

接下来就可以在这个反图上跑 Tarjan 缩点，然后拓扑排序求得答案。

细心的同学们会发现，这样有可能算重，如下图：

![](https://s11.ax1x.com/2024/02/01/pFM79y9.png)

假设点 $1$ 可以引爆的点数为 $1$，则 $2$ 和 $3$ 会被更新为 $1$，但 $4$ 会被更新为 $2$，这样就会算重。

还是利用上面的性质：每个炸弹可以引爆的炸弹编号是一段连续的区间。所以其实不需要记录引爆的点数，可以直接记录引爆区间的左右端点，每次更新是取最小最大值就可以了

---

### 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll p=1e9+7;
ll a[500001],r[500001];
struct s1{
	ll x,y;
}b[11000001];
ll d[2000001];
ll last[2000001];
struct s2{
	ll t,to;
}nxet[11000001];
ll cd=0;
void lj(ll x,ll y,bool bol){
	nxet[++cd].t=last[x];
	nxet[cd].to=y;
	last[x]=cd;
	if(bol){
		b[cd].x=x;
		b[cd].y=y;
	}
	else
		d[y]++;
}
ll n1=0,c[500001];
struct s3{
	ll l,r;
}tree[2000001];
void make_tree(ll p,ll l,ll r){
	n1=max(n1,p);
	tree[p].l=l;
	tree[p].r=r;
	if(l<r){
		ll mid=(l+r)>>1;
		make_tree(2*p,l,mid);
		make_tree(2*p+1,mid+1,r);
		lj(2*p,p,1);
		lj(2*p+1,p,1);
	}
	else
		c[l]=p;
}
void add(ll p,ll l,ll r,ll k){
	if(l<=tree[p].l && tree[p].r<=r){
		lj(p,c[k],1);
		return;
	}
	ll mid=(tree[p].l+tree[p].r)>>1;
	if(l<=mid)
		add(2*p,l,r,k);
	if(r>mid)
		add(2*p+1,l,r,k);
}
bool t[2000001];
ll cnt=0,dfn[2000001],low[2000001];
ll len=0,sta[2000001];
ll sc=0,belong[2000001],sz[2000001];
vector<ll> scc[2000001];
void Tarjan(ll u){
	t[u]=1;
	dfn[u]=low[u]=++cnt;
	sta[++len]=u;
	for(ll j=last[u];j;j=nxet[j].t){
		ll v=nxet[j].to;
		if(!dfn[v]){
			Tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(!belong[v])
			low[u]=min(low[u],dfn[v]);
	}
	if(dfn[u]==low[u]){
		sc++;
		while(1){
			scc[sc].push_back(sta[len]);
			belong[sta[len]]=sc;
			sz[sc]++;
			if(sta[len--]==u)
				break;
		}
	}
}
queue<ll> q;
ll dp1[2000001],dp2[2000001];
int main(){
	ll n;
	scanf("%lld",&n);
	for(ll i=1;i<=n;i++)
		scanf("%lld%lld",&a[i],&r[i]);
	make_tree(1,1,n);
	for(ll i=1;i<=n;i++){
		ll L1=1,R1=n;
		while(L1<R1){
			ll mid=(L1+R1)>>1;
			if(a[mid]<a[i]-r[i])
				L1=mid+1;
			else
				R1=mid;
		}
		ll L2=1,R2=n;
		while(L2<R2){
			ll mid=(L2+R2+1)>>1;
			if(a[mid]>a[i]+r[i])
				R2=mid-1;
			else
				L2=mid;
		}
		add(1,L1,L2,i);
	}
	for(ll i=1;i<=n1;i++)
		if(!t[i])
			Tarjan(i);
	ll m=cd;
	memset(last,0,sizeof(last));
	cd=0;
	for(ll i=1;i<=m;i++){
		ll x=b[i].x,y=b[i].y;
		if(belong[x]!=belong[y])
			lj(belong[x],belong[y],0);
	}
	memset(dp1,0x3f,sizeof(dp1));
	for(ll i=1;i<=n;i++){
		dp1[belong[c[i]]]=min(dp1[belong[c[i]]],i);
		dp2[belong[c[i]]]=max(dp2[belong[c[i]]],i);
	}
	for(ll i=1;i<=sc;i++)
		if(!d[i])
			q.push(i);
	while(!q.empty()){
		ll x=q.front();
		q.pop();
		for(ll j=last[x];j;j=nxet[j].t){
			ll y=nxet[j].to;
			dp1[y]=min(dp1[y],dp1[x]);
			dp2[y]=max(dp2[y],dp2[x]);
			d[y]--;
			if(!d[y])
				q.push(y);
		}
	}
	ll ans=0;
	for(ll i=1;i<=n;i++)
		ans+=i*(dp2[belong[c[i]]]-dp1[belong[c[i]]]+1)%p;
	printf("%lld",ans%p);
	return 0;
}            
```
