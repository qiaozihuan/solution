设 $p$ 为第一个满足 $\sum_{i=1}^{p}c_i\ge C$ 的位置，显然 $[1,p)$ 都无解，$[p,n]$ 都有解。  

有一个做法是，对于一个位置 $i$ 逐位确定答案，你发现需要对一个 $x$ 查询 $\sum_{1\le j\le i,w_j\subseteq x}c_j$，这是困难的。  

考虑把所有位置放到一起确定答案。设 $solve(l,r,pre,d,sum)$，表示当前要求 $[l,r]$ 的答案，确定了第 $d+1\sim k-1$ 位为 $pre$，$sum_i$ 表示 $[1,l)$ 中 $w_j$ 的第 $d+1\sim k-1$ 位是 $pre$ 的子集，且第 $0\sim d$ 位为 $i$ 的 $c_j$ 的和。这里不妨令 $pre$ 的第 $0\sim d$ 位都为 $1$。  

发现答案是不增的，所以 $[l,r]$ 的答案的第 $d$ 位有一段前缀为 $1$，一段后缀为 $0$，可以求出第一个为 $0$ 的位置 $mid$，然后递归到 $solve(l,mid-1,pre,d-1,sum')$ 和 $solve(mid,r,pre-2^d,d-1,sum')$ 就行。因为有 $sum$，所以求 $mid$ 是简单的。  

对于 $sum'$，若是递归到 $[l,mid-1]$，那么 $sum'_i=sum_i+sum_{i+2^d}$，否则 $sum'_i=sum_i$，然后将 $[l,mid-1]$ 中的物品插入进去。  

时间复杂度是 $O((n+2^k)k)$。  

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e6+5;
#define ll long long
typedef pair<int, int> pii;
typedef pair<ll, int> pli;
namespace Pinball{
	int n, k, ans[N], w[N], c[N];
	ll C, sum[23][1<<22];
	void solve(int l, int r, int pre, int d){
		if (l > r) return;
		if (d < 0){
			for (int i = l;i <= r;i++) ans[i] = pre;
			return;
		}
		int mid = r + 1;
		ll su = 0;
		for (int i = 0;i < (1 << d);i++) su += sum[d + 1][i], sum[d][i] = sum[d + 1][i];
		pre ^= (1 << d);
		for (int i = l;i <= r;i++){
			int t = w[i] & ((1 << d) - 1);
			t = w[i] - t;
			if ((t | pre) == pre) su += c[i];
			if (su >= C){
				mid = i;
				break;
			}
		}
		for (int i = l;i < mid;i++){
			int t = w[i] & ((1 << d) - 1);
			if (((w[i] - t) | pre) == pre) sum[d][t] += c[i];
		}
		solve(mid, r, pre, d - 1);
		for (int i = 0;i < (1 << d);i++) sum[d][i] = sum[d + 1][i] + sum[d + 1][i + (1 << d)];
		solve(l, mid - 1, (pre ^ (1 << d)), d - 1);
	}
	void Purgatory(){
		cin >> n >> k >> C;
		for (int i = 1;i <= n;i++) cin >> w[i] >> c[i];
		ll sc = 0;
		int p = n;
		for (int i = 1;i <= n;i++){
			sc += c[i];
			if (sc >= C){
				p = i - 1;
				break;
			}
		}
		for (int i = 1;i <= p;i++) cout << "-1\n";
		for (int i = 1;i <= p;i++) sum[k][w[i]] += c[i];
		solve(p + 1, n, (1 << k) - 1, k - 1);
		for (int i = p + 1;i <= n;i++) cout << ans[i] << '\n';
	}
}
signed main(){
	cin.tie(0)->sync_with_stdio(false);
	int T = 1;
	while (T--) Pinball::Purgatory();
	return 0;
}
```
