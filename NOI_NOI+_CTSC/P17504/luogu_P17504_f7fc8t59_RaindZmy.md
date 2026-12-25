## 前言

我不会 ACAM。这是一篇纯哈希做法的题解。

~~还有为啥你们的单哈希都能过而我的不能。~~

## 思路

分类讨论题。拼接 $s_i$ 和 $s_j$，讨论 $x \le |s_i|,|s_i|<x\le |s_j|,x > |s_j|$ 三种情况。

对于 $x \le |s_i|$ 和 $x > |s_j|$ 这两种情况不再赘述，比较简单都可以线性统计。

对于 $|s_i|<x\le |s_j|$ 这类情况题解都用到了 ACAM，对像我这样的蒟蒻不太友好，我这里分享一种哈希 + 二分的做法。

对于 $|s_i|<x\le |s_j|$ 这类情况，考虑枚举 $s_j$ 的每一个 border 长度 $k$。问题可以转化为：求是 $s_j[1:|s_j|-k]$ 后缀的 $s_i$ 的个数。

考虑二分当前 $s_j$ 的后缀在前面 $s_i$ 中出现过的最长长度。

我们可以将前面每一个 $s_i$ 的后缀都记录下来。这样若 $s_j$ 的每一段后缀 $x$ 在之前被记录过，则说明存在长度 $\ge |x|$ 的后缀。这样就可以二分了。

记录 $f_x$ 表示为 $x$ 的后缀的 $s_i$ 个数，那么若最长后缀是 $t$，答案就是 $f_t$。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 3, Bit = 2;
const long long mod[Bit] = {1000000007, 19260817}, B[Bit] = {131, 1331};
#define ll long long

struct ArrHash { // unordered_map<> 不能直接把 array<> 当成键值。
    size_t operator()(const array<long long, Bit>& a) const {
        unsigned long long x = a[0] + 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x ^= a[1] + 0x9e3779b97f4a7c15ULL + (x << 6) + (x >> 2);
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return (size_t)(x ^ (x >> 31));
    }
};

int n;
ll ans1 = 0, ans2 = 0, ans3 = 0, pw[N][Bit];
string s[N];
vector<array<ll, Bit> > sum[N];
unordered_map<array<ll, Bit>, int, ArrHash> mp1;
unordered_map<array<ll, Bit>, int, ArrHash> mp2;
unordered_map<array<ll, Bit>, int, ArrHash> mp3, f;

array<ll, Bit> has(int i, int l, int r) {
	array<ll, Bit> res;
	for (int k = 0; k < Bit; k++) res[k] = 0;
	if (l > r) return res;
	for (int k = 0; k < Bit; k++) {
		if (l != 0) res[k] = (sum[i][r][k] - sum[i][l - 1][k] * pw[r - l + 1][k] % mod[k]) % mod[k], res[k] = (res[k] % mod[k] + mod[k]) % mod[k];
		else res[k] = sum[i][r][k];
	}
	return res;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n;
	array<ll, Bit> tmp;
	for (int k = 0; k < Bit; k++) {
		pw[0][k] = 1;
		for (int i = 1; i <= 1e6; i++) 
			pw[i][k] = pw[i - 1][k] * B[k] % mod[k];
	}
	for (int k = 0; k < Bit; k++) tmp[k] = 0;
	mp3[tmp] = 1;
	for (int i = 1; i <= n; i++) {
		cin >> s[i];
		int m = s[i].size() - 1;
		// case 1
		for (int k = 0; k < Bit; k++) tmp[k] = 0;
		for (int j = s[i].size() - 1; j >= 0; j--) {
			for (int k = 0; k < Bit; k++)
				tmp[k] = (tmp[k] + (s[i][j] - 'a' + 1) * pw[s[i].size() - j - 1][k] % mod[k]) % mod[k]; 
			ans1 += mp1[tmp];
		}
		for (int k = 0; k < Bit; k++) tmp[k] = 0;
		for (int j = 0; j < (int)s[i].size(); j++) {
			for (int k = 0; k < Bit; k++)
				tmp[k] = (tmp[k] * B[k] % mod[k] + s[i][j] - 'a' + 1) % mod[k]; 
			sum[i].push_back(tmp);
			++mp1[tmp];
		}
		// case 2
		array<ll, Bit> suf, pre;
		for (int j = 0; j <= m; j++) {
			suf = has(i, m - j, m);
			pre = has(i, 0, j);
			if (pre == suf) ans3 += mp2[has(i, 0, m - j - 1)];
		}
		for (int j = 0; j <= m; j++) {
			suf = has(i, m - j, m);
			pre = has(i, 0, j);
			if (pre == suf) ++mp2[has(i, j + 1, m)];
		}
		// case 3
		array<ll, Bit> lst;
		for (int k = 0; k < Bit; k++) lst[k] = 0;
		for (int j = 0; j < m; j++) {
			suf = has(i, m - j, m);
			pre = has(i, 0, j);
			if (pre == suf) {
				int l = 0, r = m - j, mid;
				while (l <= r) {
					mid = (l + r) >> 1;
					if (mp3.count(has(i, m - j - mid, m - j - 1))) l = mid + 1;
					else r = mid - 1;
				}
				--l;
				ans2 += f[has(i, m - j - l, m - j - 1)];
			}
		}
		for (int k = 0; k < Bit; k++) tmp[k] = 0;
		for (int j = s[i].size() - 1; j >= 0; j--) {
			for (int k = 0; k < Bit; k++)
				tmp[k] = (tmp[k] + (s[i][j] - 'a' + 1) * pw[s[i].size() - j - 1][k] % mod[k]) % mod[k]; 
			if (mp3.count(tmp)) {
				lst = tmp;
			} else mp3[tmp] = 1;
			f[tmp] = f[lst];
		}
		f[tmp] = f[lst] + 1;
	}
	cout << ans1 + ans2 + ans3;
	return 0;
}



```
