:::info[Statement]{open}

给定字符串 $s,t$，求任意删去 $s$ 的一个非空子串后，$t$ 的出现次数之和。其中 $|s| \le 4 \times 10^5$，$|t| \le 2 \times 10^5$。

:::

下文记 $s[l,r]$ 为 $s$ 的子串 $[l,r]$，$n=|s|$，$m=|t|$。

考虑 $t$ 会出现在 $s$ 中的哪些位置，发现可能完全落在 $[1,l)$ 或 $(r,n]$ 中，也可能一个前缀在 $[1,l)$ 中，剩下的后缀在 $(r,n]$ 中。第一种情况只需用 KMP 或哈希找出 $t$ 在 $s$ 中的所有出现位置便可以简单地统计贡献，下文只考虑第二种情况。

记 $t[1,i]$ 出现在 $s[1,l)$ 的尾部，$t(i,m]$ 出现在 $s(r,n]$ 的头部，考虑找出 $t[1,i]$ 在 $s$ 中所有匹配的左端点（记为集合 $A_i$），及 $t(i,m]$ 在 $s$ 中所有匹配的右端点（记为集合 $B_i$），那么对于任意 $x \in A_i$，$y \in B_i$，容易得出 $(x,y)$ 是一对合法分割点的充要条件为 $y-x \ge m$。

如果暴力地对每个 $i$ 求出 $A_i,B_i$ 再统计贡献，复杂度将是 $O(n^2)$（视 $n,m$ 同阶）。但我们发现 $A,B$ 都是具有单调性的，即在 $i$ 增加的过程中，$A$ 中的元素一旦离开便不会加入，同理 $B$ 中的元素一旦加入便不会离开，考虑只在有元素加入 $B$ 或离开 $A$ 时计算贡献的变化量，例如当 $x$ 离开 $A$ 时，只需查询 $[x+m,n]$ 范围内有多少个原本会与 $x$ 产生贡献的 $y$，把这部分贡献扣掉即可。显然可用树状数组维护，总的改动次数是 $O(n)$ 的，总复杂度 $O(n \log n)$。

最后就是怎么维护元素离开 $A$ 或加入 $B$ 的时刻，对 $s$ 中的每个位置使用二分 + 哈希找到 $t$ 中能匹配的最长前缀或后缀即可。好像还可以用 exKMP，不过我不会。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN = 4e5 + 10;
const int MOD = 1e9 + 7, base = 131;
vector <int> va[MAXN], vb[MAXN];
int hashS[MAXN], hashT[MAXN], bpow[MAXN], ta[MAXN], tb[MAXN], n, m;
string s, t;
struct Fenwick_tree{
	int v[MAXN];
	int lowbit(int x){
		return x & (-x);
	}
	void modify(int u, int x){
		while (u <= n){
			v[u] += x;
			u += lowbit(u);
		}
		return;
	}
	int query(int u){
		u = min(u, n);
		if (u < 0){
			return 0;
		}
		int res = 0;
		while (u){
			res += v[u];
			u -= lowbit(u);
		}
		return res;
	}
}tra, trb;
int getHashS(int l, int r){
	if (l > r){
		return 0;
	}
	return (hashS[r] - 1ll * hashS[l - 1] * bpow[r - l + 1] % MOD + MOD) % MOD;
}
int getHashT(int l, int r){
	if (l > r){
		return 0;
	}
	return (hashT[r] - 1ll * hashT[l - 1] * bpow[r - l + 1] % MOD + MOD) % MOD;
}
int matchPre(int idx){
	int l = 0, r = min(n - idx + 1, m);
	while (r - l > 5){
		int mid = (l + r) >> 1;
		if (getHashS(idx, idx + mid - 1) == getHashT(1, mid)){
			l = mid;
		}
		else{
			r = mid;
		}
	}
	for (int i = r; i >= l; i--){
		if (getHashS(idx, idx + i - 1) == getHashT(1, i)){
			return i;
		}
	}
	return 0;
}
int matchSuf(int idx){
	int l = 0, r = min(idx, m);
	while (r - l > 5){
		int mid = (l + r) >> 1;
		if (getHashS(idx - mid + 1, idx) == getHashT(m - mid + 1, m)){
			l = mid;
		}
		else{
			r = mid;
		}
	}
	for (int i = r; i >= l; i--){
		if (getHashS(idx - i + 1, idx) == getHashT(m - i + 1, m)){
			return m - i;
		}
	}
	return m;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> s >> t;
	n = (int)s.size();
	m = (int)t.size();
	s = " " + s;
	t = " " + t;
	bpow[0] = 1;
	for (int i = 1; i <= n; i++){
		bpow[i] = 1ll * bpow[i - 1] * base % MOD;
	}
	for (int i = 1; i <= n; i++){
		hashS[i] = (1ll * hashS[i - 1] * base % MOD + (s[i] - 'a')) % MOD;
	}
	for (int i = 1; i <= m; i++){
		hashT[i] = (1ll * hashT[i - 1] * base % MOD + (t[i] - 'a')) % MOD;
	}
	for (int i = 1; i <= n; i++){
		ta[i] = matchPre(i) + 1;
		tb[i] = matchSuf(i);
		va[ta[i]].push_back(i);
		vb[tb[i]].push_back(i);
	}
	for (int i = 1; i <= n; i++){
		tra.modify(i, 1);
	}
	ll sum = 0, ans = 0;
	for (int i = 0; i < m; i++){
		for (int x : va[i]){
			sum -= trb.query(n) - trb.query(x + m - 1);
			tra.modify(x, -1);
		}
		for (int x : vb[i]){
			sum += tra.query(x - m);
			trb.modify(x, 1);
		}
		if (i > 0){
			ans += sum;
		}
	}
	for (int i = 1; i <= n - m + 1; i++){
		if (getHashS(i, i + m - 1) == getHashT(1, m)){
			int x = i, y = i + m - 1;
			ans += 1ll * x * (x - 1) / 2;
			ans += 1ll * (n - y) * (n - y + 1) / 2;
		}
	}
	cout << ans << "\n";
	return 0;
}
```

:::
