## 题意

[link](https://www.luogu.com.cn/problem/P7409)

## 题解

先跑一遍后缀数组，然后用 ST 表预处理区间后缀 lcp。

考虑把每一次询问的点 $u$ 对应的 $rk_u$ 丢进 vector 中，排序，去重。然后一开始先对排序后相邻的两个后缀两两之间用 ST 表求一下 lcp。

但是题目要求要任意两两之间的 lcp 和，因为 ST 表求 lcp 本质上是对 $height$ 数组求区间最小值。考虑一个数能够作为哪些区间的最小值。

显然对于一个序列中的某个数 $a_i$，需要预处理左边第一个小于等于它的数下标 $l_i$，右边第一个比它小的数下标 $r_i$，则 $a_i$ 的贡献为 $a_i \cdot (i-l_i) \cdot (r_i-i)$，这显然可以单调栈做。注意一些边界问题。


## Code

```cpp
// Problem: P7409
#include <bits/stdc++.h>
#define ll long long
#define sz(x) (int)x.size()
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
int n, q;
string s;
const int N = 5e5 + 5;
namespace SA {
	int sa[N], rk[N], tmp[N], ork[N], cnt[N], ht[N];
	void Getsa() {
		int m = 127, pm = m;
		F(i, 1, n) cnt[rk[i] = s[i]]++;
		F(i, 1, m) cnt[i] += cnt[i-1];
		D(i, n, 1) sa[cnt[rk[i]]--] = i;
		for (int w = 1; w <= n; w <<= 1, m = pm) {
			int cur = 0;
			F(i, n - w + 1, n) tmp[++cur] = i;
			F(i, 1, n) if (sa[i] > w) tmp[++cur] = sa[i] - w;
			F(i, 1, m) cnt[i] = 0;
			F(i, 1, n) cnt[rk[i]]++;
			F(i, 1, m) cnt[i] += cnt[i-1];
			D(i, n, 1) sa[cnt[rk[tmp[i]]]--] = tmp[i];
			pm = 0;
			F(i, 1, n) ork[i] = rk[i];
			F(i, 1, n) {
				if (ork[sa[i]] == ork[sa[i-1]] && ork[sa[i]+w] == ork[sa[i-1]+w]) rk[sa[i]] = pm;
				else rk[sa[i]] = ++pm;
			}
			if (pm == n) break;
		}
	}
	void Getht() {
		memset(ht, 0, sizeof rk);
		int k = 0;
		F(i, 1, n) {
			if (rk[i] == 1) continue;
			if (k) --k;
			while (s[i+k] == s[sa[rk[i]-1] + k]) ++k;
			ht[rk[i]] = k;
		}
	}
	int st[N][27];
	void Initst() {
		F(i, 1, n) st[i][0] = ht[i];
		F(j, 1, log2(n)) 
		F(i, 1, n - (1<<j) + 1) 
		st[i][j] = min(st[i][j-1], st[i+(1<<(j-1))][j-1]);
	}
	int Query(int l, int r) {
		int k = log2(r - l + 1);
		return min(st[l][k], st[r-(1<<k)+1][k]);
	}
}
using namespace SA;
vector<int> arr;
int stk[6000005], top, L[N], R[N], brr[N], bt; 
int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> q >> s; s = " " + s;
	Getsa(), Getht(), Initst();
	F(qq, 1, q) {
		int len; cin >> len;
		arr.clear();
		while (len--) {
			int x; cin >> x;
			arr.push_back(rk[x]);
		}
		sort(arr.begin(), arr.end()), arr.erase(unique(arr.begin(), arr.end()), arr.end());
		bt = 0, top = 0;
		F(i, 1, sz(arr)-1) brr[++bt] = Query(arr[i-1]+1, arr[i]);
		F(i, 1, bt) {
			while (top && brr[stk[top]] > brr[i]) --top;
			L[i] = i - stk[top];
			stk[++top] = i;
		}
		stk[++top] = bt + 1, brr[bt + 1] = -1;
		ll ans = 0;
		D(i, bt, 1) {
			while (top && brr[stk[top]] >= brr[i]) --top;
			ans += 1ll * brr[i] * L[i] * (stk[top] - i);
			stk[++top] = i;
		}
		cout << ans << '\n';
		F(i, 1, bt) L[i] = 0;
	}
	return 0;
}
```
