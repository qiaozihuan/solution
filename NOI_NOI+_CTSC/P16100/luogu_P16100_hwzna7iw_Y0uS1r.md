记 $f_u(x)$ 为 $u$ 的概率密度函数。将 $b_i$ 从小到大排序后得到 $c_i$。显然，$n$ 个 $c_i$ 把值域切成 $n$ 段，那么每段内的密度函数理应是连续的。所以有转移：
* 对于 $x\in[c_{i-1},c_i]$，$f_u(x)=\frac{1}{b_u}\prod\limits_{v\in son(u)}\sum\limits_{j=i+1}^n(\int_{c_j-1}^{c_j} f_v(y)dy + \int_{x}^{c_i}f_v(y)dy)$
* 对于 $x>b_u,f_u(x)=0$。
* 这里面把积分拆成若干段是因为它只分别在这些段上连续。
* $\frac{1}{b_u}$ 是均匀分布的概率密度函数。

可以观察到这个积分一定是关于 $x$ 的多项式，这个可以由积分只会使次数 $+1$ 归纳得出。所以分别维护每段上的积分多项式就行，转移的时候后缀和维护常数，再暴力做多项式乘法即可。答案就是 $\sum\limits_{i=1}^n \int_{c_{i-1}}^{c_i} f_{rt}(x)dx$。

由于多项式乘法的复杂度是经典的树上背包，所以总复杂度是 $\mathcal O(n^3)$。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int p = 1e9 + 7, N = 305;
int qpow(int a, int b) { int ret = 1; for(; b; b >>= 1, a = a * 1ll * a % p) if(b&1) ret = ret * 1ll * a % p; return ret; }
int n, m, b[N], c[N], inv[N]; vector <int> e[N];
void print(vector <int> a) { for(auto x : a) printf("%d " ,x); printf("\n"); }
vector <int> operator + (vector <int> a, vector <int> b) {
	vector <int> ans;
	for(int i = 0; i < max(a.size(), b.size()); i++) {
		int x = 0; if(i < a.size()) x += a[i]; if(i < b.size()) x += b[i];
		ans.push_back(x % p);
	}
	return ans;
}
vector <int> operator - (vector <int> a, vector <int> b) {
	vector <int> ans;
	for(int i = 0; i < max(a.size(), b.size()); i++) {
		int x = 0; if(i < a.size()) x += a[i]; if(i < b.size()) x -= b[i];
		ans.push_back((x % p + p) % p);
	}
	return ans;
}
vector <int> operator * (vector <int> a, vector <int> b) {
	vector <int> ans; ans.resize(a.size() + b.size() - 1);
	for(int i = 0; i < a.size(); i++)
		if(a[i]) for(int j = 0; j < b.size(); j++)
			(ans[i+j] += a[i] * 1ll * b[j] % p) %= p;
	return ans;
}
vector <int> operator * (vector <int> a, int k) {
	for(auto &x : a) x = x * 1ll * k % p;
	return a;
}
int cal(vector <int> a, int x) {
	int ans = 0;
	for(int i = 0, pw = 1; i < a.size(); i++, pw = pw * 1ll * x % p) (ans += pw * 1ll * a[i] % p) %= p;
	return ans;
}
vector <int> cal_int(vector <int> a) {
	a.push_back(0);
	for(int i = (int)a.size() - 2; i >= 0; i--) a[i+1] = a[i] * 1ll * inv[i+1] % p;
	a[0] = 0; return a;
}
vector <int> poly[N][N];
void dfs(int u) {
	for(int i = 1; i <= b[u]; i++) poly[u][i].push_back(1);
	for(auto v : e[u]) {
		dfs(v); int sum = 0;
		for(int i = m; i >= 1; i--) {
			if(i <= b[u]) {
				vector <int> tmp; tmp.push_back((cal(poly[v][i], c[i]) + sum) % p);
				poly[u][i] = poly[u][i] * (tmp - poly[v][i]);
			}
			(sum += (cal(poly[v][i], c[i]) - cal(poly[v][i], c[i-1])) % p) %= p;
		}
	}
	for(int i = 1; i <= b[u]; i++) poly[u][i] = cal_int(poly[u][i]);
	for(int i = 1; i <= b[u]; i++) poly[u][i] = poly[u][i] * qpow(c[b[u]], p - 2);
}
int main() {
	scanf("%d", &n); for(int i = 1; i <= n + 1; i++) inv[i] = qpow(i, p - 2);
	int rt = 0;
	for(int i = 1; i <= n; i++) {
		int fa; scanf("%d%d", &b[i], &fa); c[i] = b[i];
		if(!fa) rt = i; else e[fa].push_back(i);
	}
	sort(c + 1, c + n + 1); m = unique(c + 1, c + n + 1) - c - 1;
	for(int i = 1; i <= n; i++) b[i] = lower_bound(c + 1, c + m + 1, b[i]) - c;
	dfs(rt); int ans = 0;
	for(int i = 1; i <= b[rt]; i++) (ans += (cal(poly[rt][i], c[i]) - cal(poly[rt][i], c[i-1])) % p) %= p;
	printf("%d\n", (ans + p) % p);
	return 0;
}
```
