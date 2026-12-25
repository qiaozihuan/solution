### Hint1
枚举答案在 $A$ 中出现位置的左端点，并计算该位置对应最长公共子串长度。

### Hint2
计算一个左端点在一定长度限制内，对应的最长合法括号串长度。

### Solution

SA 的简单应用。

首先考虑 Hint1，我们拼一个大串 $A + c + B$，跑一下 SA。再枚举答案在 $A$ 中的左端点，把 $B$ 中所有后缀的 rank 排序。则与左端点 rank 最近的 $B$ 的两个后缀为候选答案，求出 LCP 取最大值即可。

因为是单种括号匹配，将 `(` 视作 $+1$，`)` 视作 $-1$，记 $pre$ 为前缀和。

假设 $i$ 为枚举的左端点，相当于找出最大的 $j$，满足：

- $pre_j = pre_{i - 1}$。
- $\underset{i\le k \le j}{\min}pre_k = pre_{i - 1}$。

对 $pre$ 维护 ST 表，两个二分分别处理即可。时空复杂度 $\Theta(n\log n)$。

### Code

``` cpp
#include<bits/stdc++.h>
#define endl '\n'
#define MSOD

using namespace std;
using ll = long long;

const int N = 1e6 + 5;

int sa[N], rk[N], id[N], sm[N], ork[N], f[N][22], ht[N][22];
string s, t, z;

void bld(int n) {
	int m = 70;
	int t = max(m, n);
	fill(sa, sa + t + 3, 0), fill(rk, rk + t + 3, 0), fill(sm, sm + t + 3, 0), fill(ork, ork + t + 3, 0);
	for(int i = 0 ; i <= n + 3 ; i ++) memset(ht[i], 0x3f, sizeof ht[i]);
	for(int i = 1 ; i <= n ; i ++) sm[rk[i] = z[i]] ++;
	for(int i = 1 ; i <= m ; i ++) sm[i] += sm[i - 1];
	for(int i = n ; i ; i --) sa[sm[rk[i]] --] = i;
	for(int w = 1, p = 0 ; ; m = p, p = 0, w <<= 1) {
		for(int i = n - w + 1 ; i <= n ; i ++) id[++ p] = i;
		for(int i = 1 ; i <= n ; i ++) if(sa[i] > w) id[++ p] = sa[i] - w;
		fill(sm + 1, sm + m + 1, 0);
		for(int i = 1 ; i <= n ; i ++) sm[rk[i]] ++, ork[i] = rk[i];
		for(int i = 1 ; i <= m ; i ++) sm[i] += sm[i - 1];
		for(int i = n ; i ; i --) sa[sm[rk[id[i]]] --] = id[i];
		p = 0;
		for(int i = 1 ; i <= n ; i ++) rk[sa[i]] = (ork[sa[i]] == ork[sa[i - 1]] && ork[sa[i] + w] == ork[sa[i - 1] + w] ? p : ++ p);
		if(p == n) break;
	}
	for(int i = 1, k = 0 ; i <= n ; i ++) {
		if(k) k --;
		while(z[i + k] == z[sa[rk[i] - 1] + k]) k ++;
		if(rk[i] != 1) ht[rk[i]][0] = k;
	}
	for(int j = 1 ; (1 << j) <= n ; j ++) for(int i = 1 ; i + (1 << j) - 1 <= n ; i ++) ht[i][j] = min(ht[i][j - 1], ht[i + (1 << j - 1)][j - 1]);
	return;
}

int lcp(int i, int j) {
	if(i > j) swap(i, j);
	i ++;
	int k = __lg(j - i + 1);
	return min(ht[i][k], ht[j - (1 << k) + 1][k]);
}

int get(int l, int r) {
	int k = __lg(r - l + 1);
	return min(f[l][k], f[r - (1 << k) + 1][k]);
}

int n, m;

void TEST() {
	cin>>s>>t;
	n = s.size(), m = t.size();
	z = " " + s + "0" + t + "1";
	s = " " + s, t = " " + t;
	bld(n + m + 1);
	vector<int> vc;
	vc.push_back(0), vc.push_back(2e9);
	for(int i = 1 ; i <= m ; i ++) vc.push_back(rk[n + i + 1]);
	sort(begin(vc), end(vc));
	for(int i = 1 ; i <= n ; i ++) sm[i] = sm[i - 1] + (s[i] == '(' ? 1 : -1), memset(f[i], 0x3f, sizeof f[i]), f[i][0] = sm[i];
	for(int j = 1 ; (1 << j) <= n ; j ++) for(int i = 1 ; i + (1 << j) - 1 <= n ; i ++) f[i][j] = min(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
	int ans = -1;
	for(int i = 1 ; i <= n ; i ++) {
		int x = rk[i], tor = 0;
		int pr = *lower_bound(begin(vc), end(vc), x), sf = *(-- upper_bound(begin(vc), end(vc), x));
		if(pr != 0 && pr != 2e9) tor = max(tor, lcp(pr, x));
		if(sf != 0 && sf != 2e9) tor = max(tor, lcp(sf, x));
		if(tor == 0) continue;
		tor = min(n, i + tor - 1);
		int L = i, R = tor, bd = i;
		while(L <= R) {
			int mid = (L + R) >> 1;
			if(get(i, mid) >= sm[i - 1]) bd = mid, L = mid + 1;
			else R = mid - 1;
		}
		if(get(i, bd) > sm[i - 1]) continue;
		L = i, R = bd;
		int bd1 = -1;
		while(L <= R) {
			int mid = (L + R) >> 1;
			if(get(mid, bd) == sm[i - 1]) bd1 = mid, L = mid + 1;
			else R = mid - 1; 
		}
		if(bd1 - i + 1 >= 1) ans = max(ans, bd1 - i + 1);
	}
	cout<<(ans == -1 ? 0 : ans)<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
