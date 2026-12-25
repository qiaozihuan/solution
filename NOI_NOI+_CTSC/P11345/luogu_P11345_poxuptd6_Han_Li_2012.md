### 题外话
模拟赛题目，一点都不会。看了题解和 std 才有点会的。

### 解法
（以下默认树以 $1$ 为根）

枚举 $l$ 计算答案是不好做的，所以考虑枚举每一条边 $(u,v)$，算它的贡献，即以有多少区间 $(l,r)$ 满足 $(l,r)$ 中的点都在 $u,v$ 中深度较大者的子树内或子树外（但我还是不会）。

显然维护连续段可以用 set，代码有（fei）点（chang）复杂，具体看代码的 ins 函数。

但是如果对于每棵子树就重新计算答案那复杂度就 $O(n^2 \log_2n)$ 了，考虑树上启发式合并。树上启发式合并具体见 [我的博客](https://blog.csdn.net/Bree0307/article/details/155002489)。

### 时间复杂度
set 复杂度 $O(\log n)$，树上启发式合并 $O(n\log n)$，总复杂度是 $O(n\log^2n)$。
```
#include <bits/stdc++.h>
using namespace std;
#define fin(x) freopen(x,"r",stdin)
#define fout(x) freopen(x,"w",stdout)
#define pre(i,n) for(int i = n;i;--i)
#define rep(i,n) for(int i = 1;i <= n;++i)
#define rpt(i,a,n) for(int i = a;i <= n;++i)
#define ll long long
#define swap(x,y) (x ^= y ^= x ^= y)
#define debug cout<<"Help!\n"<<endl
typedef pair <int,int> pii;
constexpr int N = 2.5e5 + 5,mod = 1e9 + 7;
int siz[N],son[N],val[N],tot,n,now,u,v,c,ans;
vector <pii> g[N];
vector <int> U,V,W;
void dfs(int u,int fa){//求重儿子
	siz[u] = 1;
	for(pii i : g[u]){
		int v = i.first,c = i.second;
		if(v == fa) continue;
		val[v] = c,dfs(v,u),siz[u] += siz[v];
		if(siz[v] > siz[son[u]]) son[u] = v;
	}
}
set <pii> s;
inline int C(int x){
	return (ll)x * (x + 1) / 2 % mod;//l到r的区间数
}
inline void ins(int u){//加入节点
	auto i = s.upper_bound((pii){u,mod});
	--i;
	int l = i->first,r = i->second;
	bool a = (u == l),b = (u == r);
	if(!a && !b){
		now = (now + C(r - l + 1)) % mod;
		now = (now - C(u - l) + mod) % mod;
		now = (now - C(r - u) + mod) % mod;
		now = (now - 1 + mod) % mod;
		s.erase(i);
		s.insert({l,u - 1}),s.insert({u,u}),s.insert({u + 1,r});
	}
	else if(!a && b){
		if(u == n){
			now = ((ll)now + C(r - l + 1) - C(u - l) + mod - 1 + mod) % mod;
			s.erase(i);
			s.insert({l,u - 1}),s.insert({u,u});
		}
		else {
			++i;
			int tl = i->first,tr = i->second;
			now = ((ll)now + C(r - l + 1) + C(tr - tl + 1)) % mod;
			now = ((ll)now - C(u - l) + mod - C(tr - (tl - 1) + 1) + mod) % mod;
			s.erase({l,r}),s.erase({tl,tr});
			s.insert({l,r - 1}),s.insert({tl - 1,tr});
		}
	}
	else if(a && !b){
		if (u == 1){
			now = ((ll)now + C(r - l + 1) - C(r - u) + mod - 1 + mod) % mod;
			s.erase(i);
			s.insert({l + 1,r}),s.insert({u,u});
		}
		else {
			--i;
			int tl = i->first, tr = i->second;
			now = ((ll)now + C(r - l + 1) + C(tr - tl + 1)) % mod;
			now = ((ll)now - C(r - u) + mod - C((tr + 1) - tl + 1) + mod) % mod;
			s.erase({tl,tr}),s.erase({l,r});
			s.insert({l + 1,r}),s.insert({tl,tr + 1});
		}
	}
	else {
		int tl = u,tr = u;
		if(i != s.begin()) --i,tl = i->first,++i;
		++i;
		if(i != s.end()) tr = i->second;
		now = (now + C(r - l + 1)) % mod;
		s.erase({l, r});
		if(tl ^ u){
			s.erase({tl, u - 1});
			now = (now + C(u - tl)) % mod;
		}
		if(tr ^ u){
			s.erase({u + 1, tr});
			now = (now + C(tr - u)) % mod;
		}
		s.insert({tl, tr});
		now = (now - C(tr - tl + 1) + mod) % mod;
	}
}
inline void init(){//清空
	now = 0,s.clear();
	s.insert({1,n});
}
void work(int u,int fa){//加子树中的点
	ins(u);
	for(pii i : g[u]){
		int v = i.first;
		if(v == fa) continue;
		work(v,u);
    }
}
void dsu(int u,int fa){//启发式合并
	if(!son[u]){
		ins(u),ans = (ans + (ll)val[u] * now) % mod;
		return;
	}
	for(pii i : g[u]){
		int v = i.first;
		if(v == fa || v == son[u]) continue;
		dsu(v,u);
		init();
	}
	dsu(son[u],u);
	for(pii i : g[u]){
		int v = i.first;
		if(v == fa || v == son[u]) continue;
		work(v,u);
	}
	ins(u),ans = (ans + (ll)val[u] * now) % mod;
}
int maintenance_costs_sum(vector <int> U,vector <int> V,vector <int> W){
	n = U.size() + 1;
	rep(i,n - 1){
		u = U[i-1] + 1,v = V[i-1] + 1,c = W[i-1];
		g[u].emplace_back((pii){v,c}),g[v].emplace_back((pii){u,c});
	}
	dfs(1,0),init(),dsu(1,0);
	return ans;
}
```
