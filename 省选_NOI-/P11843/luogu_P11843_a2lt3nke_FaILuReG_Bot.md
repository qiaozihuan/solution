## Solution

这个入赛时把子序列看成子串，虚空思考 1h，望周知。

对于一个区间 $[l, r]$，我们一定是贪心地去取区间内为 $1$ 的数，记 $[l, r]$ 内 $1$ 的个数为 $P$。

若 $k \le P$，必存在一种构造使得全为 $1$，直接计算贡献即可。

对于 $k > P$ 的情况，贪心地把区间后端起的一段 $0$ 加入计算贡献。

考虑求出一个分界点，使得前一段只选 $1$，后一段全部选入，且选中长度总和为 $k$。

分界点可以通过二分求得。

前一段贡献计算同 $k \le P$ 的情况，后一段贡献计算可以通过类似哈希的思路解决。

可以对每个 $0 / 1$ 段的端点离散化。 

时间复杂度 $O(Q \log^2 M)$。

## Code

```cpp
#include <bits/stdc++.h>
#define int long long
#define File(x) freopen(x".in", "r", stdin), freopen(x".out", "w", stdout)
#define rep(i, l, r) for (int i = (l), i##END = (r); i <= i##END; i ++)
#define dwn(i, r, l) for (int i = (r), i##END = (l); i >= i##END; i --)
using namespace std;

const int N = 4e5 + 5, MOD = 1e9 + 7;
int n, m, q;
int pl[N], pr[N], G[N];
int L[N], R[N], val[N], b[N], tot = 0;
int sum[N], rev[N];

int qpow(int x, int y){
	int ans = 1;
	for (; y; y >>= 1){
		if (y & 1) ans = 1ll * ans * x % MOD;
		x = 1ll * x * x % MOD;
	} return ans;
}

int B1(int len){ return (qpow(2, len) + MOD - 1) % MOD; }

int c1(int l, int r){
	int Pl = lower_bound(R + 1, R + tot + 1, l) - R;
	int Pr = lower_bound(R + 1, R + tot + 1, r) - R;
	if (Pl == Pr) return rev[Pl] * (r - l + 1);
	int su = 0;
	if (Pl + 1 <= Pr - 1) su += sum[Pr - 1] - sum[Pl];
	su += rev[Pl] * (R[Pl] - l + 1);
	su += rev[Pr] * (r - L[Pr] + 1); 
	return su;
}

int c0(int l, int r){
	return r - l + 1 - c1(l, r);
}

int calc(int l, int r){
	int Pl = lower_bound(R + 1, R + tot + 1, l) - R;
	int Pr = lower_bound(R + 1, R + tot + 1, r) - R;
	if (Pl == Pr) return rev[Pl] * B1(r - l + 1);
	int su = 0;
	if (Pl + 1 <= Pr - 1) su = (G[Pr - 1] - G[Pl] * qpow(2, R[Pr - 1] - R[Pl]) % MOD + MOD) % MOD;
	su = su * qpow(2, r - L[Pr] + 1) % MOD + rev[Pr] * B1(r - L[Pr] + 1), su %= MOD;
	su = su + rev[Pl] * B1(R[Pl] - l + 1) * qpow(2, r - R[Pl]) % MOD, su %= MOD;
	return su;
} 

void MilkyDragon(){
	cin >> n >> m >> q;
	rep(i, 1, m) cin >> pl[i] >> pr[i];
	rep(i, 1, m) b[++ tot] = pl[i], b[++ tot] = pr[i] + 1;
	b[++ tot] = 1;
	sort(b + 1, b + tot + 1); tot = unique(b + 1, b + tot + 1) - b - 1;
	rep(i, 1, m) pl[i] = lower_bound(b + 1, b + tot + 1, pl[i]) - b;
	rep(i, 1, m) pr[i] = lower_bound(b + 1, b + tot + 1, pr[i] + 1) - b;
	rep(i, 1, m) rev[pl[i]] ^= 1, rev[pr[i]] ^= 1;
	rep(i, 1, tot) rev[i] ^= rev[i - 1];
	b[tot + 1] = n + 2;
	rep(i, 1, tot) L[i] = b[i], R[i] = b[i + 1] - 1,
		sum[i] = sum[i - 1] + (R[i] - L[i] + 1) * rev[i];
	
	rep(i, 1, tot) G[i] = G[i - 1] * qpow(2, R[i] - L[i] + 1) + (
		rev[i] == 1 ? B1(R[i] - L[i] + 1) : 0) % MOD, G[i] %= MOD;
	while (q --){
		int l, r, k; cin >> l >> r >> k;
		int P = c1(l, r), res;
		if (k <= P) res = B1(k);
		else {
			int ql = l, qr = r;
			while (ql < qr){
				int mid = ql + qr >> 1;
				if (c0(mid, r) <= k - P) qr = mid;
				else ql = mid + 1;
			}
			int LenR = r - ql + 1, LenL = k - LenR;
//			cout << LenL << ' ' << LenR << '\n';
			res = 1ll * B1(LenL) * qpow(2, LenR) % MOD;
			res = (res + calc(ql, r)) % MOD;
		}
		cout << res << '\n';
	}
}

signed main(){
	ios::sync_with_stdio(0); cin.tie(0), cout.tie(0);
	int T = 1; while (T --) MilkyDragon();
	return 0;
}
```
