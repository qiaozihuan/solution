考虑分类讨论 $H_i,H_j,H_k$ 和 $j-i,k-j,k-i$ 的对应关系，可以将问题分为六类。下面进行一一讲解。

1. 当 $H_i=j-i,H_j=k-j,H_k=k-i$ 时，我们考虑直接枚举 $i$，那我们就有 $j=H_i+i,k=H_j+j$。检验一下 $H_k=k-i$ 是否成立即可。

2. 当 $H_i=j-i,H_j=k-i,H_k=k-j$ 时，我们考虑直接枚举 $i$，那我们就有 $j=H_i+i,k=H_j+i$。检验一下 $H_k=k-j$ 是否成立即可。

3. 当 $H_i=k-j,H_j=j-i,H_k=k-i$ 时，我们考虑直接枚举 $k$，那么 $i=k-H_k,j=k-H_i$，只需检验 $H_j=j-i$ 是否成立即可。

4. 当 $H_i=k-i,H_j=j-i,H_k=k-j$ 时，我们考虑直接枚举 $i$，那么 $k=H_i+i,j=k-H_k$，只需检验 $H_j=j-i$ 是否成立即可。

5. 当 $H_i=k-i,H_j=k-j,H_k=j-i$ 时，我们考虑直接枚举 $i$，那么 $k=H_i+i,j=H_k+i$，只需检验 $H_j=k-j$ 是否成立即可。

6. 当 $H_i=k-j,H_j=k-i,H_k=j-i$ 时，可以把三个条件等价转化成，$i+H_i=k-H_k,j-H_j=i-H_i,k+H_k=j+H_j$。显然，对于每一个 $i$，把 $i-H_i$ 和 $i+H_i$ 之间连一条边，图的三元环个数即为答案。

#### 细节

我们考虑，如果一个三元组 $(i,j,k)$ 同时满足了几种不同的情况，应该如何处理？

暴力做法就是，由于答案的个数是 $O(\sqrt{n})$ 的，所以我们可以把所有合法的答案都在 $\text{set}$ 中去重。这样的复杂度是 $O(n\sqrt{n}\log n)$，而且代码比较难写。

但是我们注意到前 $5$ 种情况的答案个数是 $O(n)$ 的，所以我们暴力用 $\text{set}$ 去重前面的情况，并在把这些答案加入 $\text{set}$ 的时候保证他们不满足第 $6$ 种情况。

这样答案就是 $\text{set}$ 的不同元素个数与第 $6$ 种情况的答案之和，总复杂度是 $O(n\log n+n\sqrt{n})$ 的。

另外注意，在求三元环的时候，$i-H_i$ 可能会出现负数，要加上一个偏移量 $B$。

#### 代码

```Cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=4000010,B=2000000;
ll u[N],v[N],d[N],n;
vector<int>G[N];
vector<int>h;
bool st[N];
ll sz;
ll hsh(ll i,ll j,ll k){
	return i*sz*sz+j*sz+k;
}
unordered_map<ll,bool>mp;
bool check(ll i,ll j,ll k){
	if(i<0||j<0||k<0)return 0;
	if(i>=sz||j>=sz||k>=sz)return 0;
	if(h[i]==k-j&&h[j]==k-i&&h[k]==j-i)return 0;
	return 1;
}
void solve_ji_kj_ki(){
	for(ll i=0;i<sz;i++){
		ll j=h[i]+i;
		if(j<0||j>=sz)continue;
		ll k=h[j]+j;
		if(!check(i,j,k))continue;
		if(h[k]==k-i)mp[hsh(i,j,k)]=1;
	}
}
void solve_ji_ki_kj(){
	for(ll i=0;i<sz;i++){
		ll j=i+h[i];
		if(j<0||j>=sz)continue;
		ll k=h[j]+i;
		if(!check(i,j,k))continue;
		if(h[k]==k-j)mp[hsh(i,j,k)]=1;
	}
}
void solve_kj_ji_ki(){
	for(ll k=0;k<sz;k++){
		ll i=k-h[k];
		if(i<0||i>=sz)continue;
		ll j=k-h[i];
		if(!check(i,j,k))continue;
		if(h[j]==j-i)mp[hsh(i,j,k)]=1;
	}
}
void solve_ki_ji_kj(){
	for(ll i=0;i<sz;i++){
		ll k=h[i]+i;
		if(k<0||k>=sz)continue;
		ll j=k-h[k];
		if(!check(i,j,k))continue;
		if(h[j]==j-i)mp[hsh(i,j,k)]=1;
	}
}
void solve_ki_kj_ji(){
	for(ll i=0;i<sz;i++){
		ll k=h[i]+i;
		if(k<0||k>=sz)continue;
		ll j=h[k]+i;
		if(!check(i,j,k))continue;
		if(h[j]==k-j)mp[hsh(i,j,k)]=1;
	}
}
ll solve_kj_ki_ji(){
	ll m=sz;
	for(ll i=1;i<=m;i++)u[i]=i-h[i-1]+B,v[i]=i+h[i-1]+B;
	for(ll i=1;i<=m;i++)d[u[i]]++,d[v[i]]++;
	for(ll i=1;i<=m;i++)
		if(d[u[i]]>d[v[i]]||d[u[i]]==d[v[i]]&&u[i]>v[i])G[v[i]].push_back(u[i]);
		else G[u[i]].push_back(v[i]);
	ll res=0;
	for(ll i=0;i<=sz*2+B;i++){
		for(auto j:G[i])st[j]=1;
		for(auto j:G[i])for(auto k:G[j])res+=st[k];
		for(auto j:G[i])st[j]=0;
	}
	return res;
}
ll count_triples(vector<int>h){
	ll res=0;sz=h.size();
	::h=h;
	solve_ji_kj_ki();
	solve_ji_ki_kj();
	solve_kj_ji_ki();
	solve_ki_kj_ji();
	solve_ki_ji_kj();
	res=mp.size();
	res+=solve_kj_ki_ji();
	return res;
}
```
