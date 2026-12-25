转移带环的 DP。

---

先一遍拓扑排序删去所有无解的点和到达无解的点的边。

考虑一种 DP。记 $f_u$ 表示从点 $u$ 出发进入一个环的初始资产，那么这个 DP 的转移是**带环**的。

但是现在有一些点的 $f$ 值是可以确定的。

考虑 $g_u=\min\limits_{i\in out_u}r_i$ **最大**的 $u$（$out_u$ 为 $u$ 的出边），那么 $f_u=g_u$，理由：

- 首先 $f_u$ 不能 $<g_u$，否则无法从 $u$ 的任意一条出边离开 $u$；
- 然后 $f_u=g_u$ 时：由于 $g_u\ge g_v$，且资产是**单调不降**的，所以他从 $u$ 出发到达任意一个点后都可以继续走。

然后进一步考虑那些 $f_u$ 可以确定。

将目前没有确定的 $f$ 值看做为 $0$，则使 $d_u=\min\limits_{i\in out_u}\{\max(r_i,f_{b_i}-p_i)\}$ 最大的 $u$ 的 $f$ 值为 $d_u$，理由和前面的类似。

于是我们可以用 $\text{multiset}$ 维护 $d_u$（$g_u$ 可以看做是 $d_u$ 的特殊情况）。

具体的：
- 对于每个 $u$ 使用一个 $\text{multiset}$ 维护对于每条 $i\in out_u$，$\max(r_i,f_{b_i}-p_i)$，则 $d_u$ 为这个 set 中的最小值；
- 再另外维护一个 $\text{multiset}$ 记录所有的 $f_u$ 未确定的 $u$ 的 $d_u$。

时间复杂度 $O(n\log n)$。
:::info[代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define pb push_back
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll A=2e5+5;
ll rd(){ll x=0;char c=getchar();while(!isdigit(c))c=getchar();
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x;}
struct edg{ll v,r,p;};vector<edg> e[A];//反向边 
ll n,m,f[A],in[A];bool ok[A];
multiset<ll> d[A];set<pair<ll,ll> > h;
int main(){n=rd();m=rd();
	F(i,1,m){ll u=rd(),v=rd(),r=rd();e[v].pb({u,r,rd()});in[u]++;}
	queue<ll> q;
	F(i,1,n)if(!in[i])q.push(i);
	while(q.size()){
		ll u=q.front();q.pop();ok[u]=1;f[u]=-1;
		for(edg o:e[u])if(!--in[o.v])q.push(o.v);
	}
	F(u,1,n)if(!ok[u])for(edg o:e[u])if(!ok[o.v])d[o.v].insert(o.r);
	F(u,1,n)if(!ok[u])h.insert({*d[u].begin(),u});
	
	while(h.size()){auto it=h.end();it--;
		ll u=(*it).second,x=(*it).first;
		f[u]=x;ok[u]=1;h.erase(it);
		
		for(edg o:e[u])if(!ok[o.v]){
			h.erase({*d[o.v].begin(),o.v});
			d[o.v].erase(d[o.v].lower_bound(o.r));
			d[o.v].insert(max(o.r,f[u]-o.p));
			h.insert({*d[o.v].begin(),o.v});
		}
	}
	F(i,1,n)printf("%lld ",f[i]);
	return 0;
}
```
:::
