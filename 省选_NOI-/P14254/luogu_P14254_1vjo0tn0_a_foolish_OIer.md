首先我们证明有 $d_{b_1}=d_{b_2}=\ldots=d_{b_n}$。

一方面，题目要求 $d_{b_i}\le d_{b_{i+1}}$，另一方面，若 $d_{b_1} > d_{b_i} (i \ge 2)$，那么就一定有 $d_{b_1} \notin S_i$，矛盾。

记以 $x$ 为根的子树的点在原树的最大深度为 $m_x$，显然有 $m_{b_1} \le m_{b_{i}} (i \ge 1)$。

这样我们可以对同一深度的点算贡献，考虑枚举 $b_1$，记这一深度 $m_i \ge m_{b_1}$ 的点有 $x$ 个，这一深度 $m_i = m_{b_1}$ 的点有 $y$ 个，

首先我们让以 $1$ 为根的最大在原树的深度 $>m_{b_1}$，由于有 $k+1$ 个连通块，所以 $x$ 至少为 $k+1$，又因为至少有一个点 $i$ 满足 $m_i=m_{b_1}$，容斥原理可以求出有 $(C_{x-1}^{k-1}-C_{x-y}^{k-1})(k-1)!$ 种方案。

然后让以 $1$ 为根最大在原树的深度 $=m_{b_1}$，这时要求 $x=k-1$ 且 $y<k$，因为我们不仅要全部堵上，还要给以 $1$ 为根的留位置，这显然有 $(k-1)!$ 种。

对于 $x,y$ 的求解，可以排序后双指针做掉，单个测试用例时间复杂度 $O(n \log n)$。

VP 代码（无注释版，否则根本没法看）：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'

const int N = 1e6 + 10;
const int mod = 998244353;

int n,k,V;
int dep[N],mxdep[N],fac[N],ifac[N];
struct node{
	int id,mx;
};
vector <int> g[N];
vector <node> v[N];

bool cmp (node x,node y){
	return x.mx > y.mx;
}
void dfs (int u,int fa){
	mxdep[u] = dep[u] = dep[fa] + 1;
	for (auto v : g[u]){
		if (v == fa) continue;
		dfs(v,u);
		mxdep[u] = max(mxdep[u],mxdep[v]);
	} 
	v[dep[u]].push_back((node){u,mxdep[u]});
	V = max(V,dep[u]);
}
int C (int x,int y){
	if (x < y) return 0;
	return fac[x] * ifac[y] % mod * ifac[x - y] % mod;
}
void solve(){
	cin >> n >> k;
	for (int u = 2 ; u <= n ; u++){
		int v; cin >> v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	V = 0; dfs(1,0);
	int ans = 0;
	for (int i = 2 ; i <= V ; i++){
		sort(v[i].begin(),v[i].end(),cmp);
		int now = 0,now2 = 0,sz = v[i].size(); 
		int lst = 0,cnt = 0;
		for (int j = 0 ; j < sz ; j++){
			int mx = v[i][j].mx;
			if (mx != lst) lst = mx,cnt = 0;
			while (now < sz && v[i][now].mx >= mx){
				cnt += (v[i][now].mx == mx);
				now++;
			}
			while (now2 < sz && v[i][now2].mx > mx) now2++;
			int res = 0;
			if (now >= k + 1) res = ((C(now - 1,k - 1) - C(now - cnt,k - 1) + mod) % mod) * fac[k - 1] % mod;
			ans = (ans + res) % mod;
			if (now2 == k - 1 && now != k) ans = (ans + fac[k - 1]) % mod;
		}
	}
	cout << ans << endl;
}
int expow (int a,int b){
	int sum = 1,base = a;
	while (b){
		if (b & 1) sum = sum * base % mod;
		base = base * base % mod;
		b >>= 1;
	}
	return sum;
}
void init(){
	fac[0] = ifac[0] = 1;
	for (int i = 1 ; i <= 1e6 ; i++){
		fac[i] = fac[i - 1] * i % mod;
		ifac[i] = expow(fac[i],mod - 2);
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	init(); 
	int T = 1; //cin >> T;
	while (T--) solve();
	return 0; 
}
```
