## 分析

网络流。

首先对于每一场比赛我们有两种选择：$s$ 赢 $t$ 输或 $s$ 输 $t$ 赢。

我们考虑先让所有人都输所有的比赛，那么我们后面的决策就变成了 $s$ 赢或者 $t$ 赢，接下来考虑一个球队赢的场数加 $1$，输的场数减少 $1$ 的贡献，大概是这样的：

（$x$ 是目前赢的场数，$n$ 是总场数，容易发现 $n$ 是固定的）

原来的贡献：$cx^2+d(n-x)^2=cx^2+dn^2+dx^2-2dnx$。

“扳回”一场后的贡献：$c(x+1)^2+d(n-x-1)^2=cx^2+c+2cx+dn^2+dx^2+d-2dnx-2dn+2dx$。

用第二个式子减去第一个式子得到增量等于 $c+2cx+d-2dn+2dx$。

容易发现 $x$ 越大时，扳回一场后贡献就会越大，我们肯定是想要较小的代价的，于是确定使用最小费用最大流。

对于某个队伍向汇点连接最多扳回场数数量的边，流量都是 $1$，然后边权就是当 $x=now+i$ 时扳回 $1$ 场后加的贡献。（$now$ 是最坏情况下赢多少场，$i$ 的取值范围是 $0$ 到最好情况下赢的场数减去 $now$ 的值）

然后每一场比赛必然有一个队伍获胜，建立一个虚点 $p$，$s$ 向 $p$ 连接边权为 $0$，流量为 $1$ 的边，$p$ 向那两只队伍连接边权为 $0$，流量为 $1$ 的边。

这个流量一定会流到一个队伍所代表的点上，然后因为 $x$ 越大，边权就会越大，我们费用流跑出来的结果一定是覆盖了一段前缀，容易发现这是最优值，故直接跑是对的。

## 时间复杂度

总的点数是 $O(n+m)$，边数是 $O(m)$ 级别的，正常写的费用流都可以通过。

## 代码

代码中使用了多路增广这个小技巧。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 500005
using namespace std;
ll n,m,s,t,inf,i,j,a[N],b[N],c[N],d[N],del[N],id[N],x,y;
ll la[N],ne[N],to[N],val[N],tot=1,vis[N],viss[N],q[N],he,ta,ans1,ans2,w[N],dis[N];
inline void merge(ll x,ll y,ll z,ll c){
	tot++,ne[tot] = la[x],la[x] = tot,to[tot] = y,val[tot] = z,w[tot] = c;
	tot++,ne[tot] = la[y],la[y] = tot,to[tot] = x,val[tot] = 0,w[tot] = -c;
}
bool spfa(){
	for(ll i=0;i<inf;i++) dis[i]=0x3f3f3f3f3f3f3f3f;
	q[he=ta=1]=s;
	dis[s]=0;
	while(he<=ta){
		ll tmp = q[he++];
		vis[tmp] = 0;
		for(ll i=la[tmp];i;i=ne[i]){
			if(val[i]>0&&dis[to[i]]>dis[tmp]+w[i]){
				dis[to[i]] = dis[tmp]+w[i];
				if(!vis[to[i]]) vis[to[i]]=1,q[++ta]=to[i];
			}
		}
	}
	return dis[t]<=1e18;
}
ll dfs(ll x,ll step){
	if(x==t) return step;
	viss[x] = 1;
	ll used = 0;
	for(ll i=la[x];i;i=ne[i]){
		if(dis[x]+w[i]==dis[to[i]]&&val[i]>0&&!viss[to[i]]){
			ll temp = dfs(to[i],min(val[i],step-used));
			val[i] -= temp,val[i^1] += temp,used += temp;
			if(used==step) return used;
		}
	}
	return used;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	s=0,t=1,inf=2;
	for(i=1;i<=n;i++) cin>>a[i]>>b[i]>>c[i]>>d[i],id[i]=inf++;
	while(m--){
		cin>>x>>y;
		merge(s,inf,1,0),merge(inf,id[x],1,0),merge(inf,id[y],1,0);
		b[x]++,b[y]++,del[x]++,del[y]++,inf++;
	}
	for(i=1;i<=n;i++){
		ans2+=c[i]*a[i]*a[i]+d[i]*b[i]*b[i];
		for(j=1;j<=del[i];j++) merge(id[i],t,1,c[i]+2*c[i]*(a[i]+j-1)+d[i]-2*d[i]*(a[i]+b[i])+2*d[i]*(a[i]+j-1));
	}
	while(spfa()){
		for(i=0;i<inf;i++) viss[i]=0;
		ll temp = dfs(s,1e18);
		ans1 += temp,ans2 += temp*dis[t];
	}
	cout<<ans2<<endl;
	return 0;
} 
/*
Input:
3 3
1 0 2 1
1 1 10 1
0 1 3 3
1 2
2 3
3 1

Output:
43
*/
```
