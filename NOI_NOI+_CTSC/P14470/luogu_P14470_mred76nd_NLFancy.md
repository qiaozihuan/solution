牛牛博弈论。

首先，由于有区间询问，不难想到区间 dp 维护这个东西的 SG 值。直接枚举选择了区间中那种存在的值，直接做是 $O(n^3V)$ 精细实现可以做到 $O(n^2V)$。

这个转移的过程看起来不太能压缩时间，考虑减少状态。

当一个连续的段内某个数 $x$ 被删去后，剩余段中，除了两边两个散的，余下形如 $[l,r]$ 的区间一定有 $a_{l-1}=x=a_{r+1}$。而两个散段则是 $[l,r]$ 满足 $\sum_{i=l}^{r}\left[a_i=x\right]=0$ 且 $\left[a_{l-1}=x\right]\oplus\left[a_{r+1}=x\right]=1$。

第一种是 $O(n)$ 量级的，第二种是 $O(nV)$ 量级的，可以直接 dp 了。

实现比较困难，我的写法是右端点从左往右移动，左端点从右往左处理对应的 dp 值。对于 $a_{l-1}=x=a_{r+1}$ 的段将他的 dp 值挂到 $r+1$ 对应的位置上，做前缀和即可，时间复杂度 $O(nV^2)$ 可以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5, V = 32;
int n, q, a[N], lst[N][V + 2], nxt[N][V + 2], ct[N][V + 2], sm[N][V + 2], dp[N * V * 2], cnt;
vector<int> hs[N], idl[N], idr[N];
int gt(int l, int r) {
	if(ct[r][a[r]] - ct[l - 1][a[r]] == r - l + 1) return cnt + 1;
	if(r != n && lst[r][a[r + 1]] < l) return idr[r][r - l];
	if(l != 1 && nxt[l][a[l - 1]] > r) return idl[l][r - l];
	return 0;
}
int main() {
	scanf("%d%d", &n, &q);
	for(int i = 1; i <= n; i++) {
		scanf("%d", &a[i]);
		for(int j = 1; j <= V; j++) lst[i][j] = lst[i - 1][j], ct[i][j] += ct[i - 1][j];
		int l = lst[i][a[i]] + 1, r = i - 1;
		for(int j = l; j <= r; j++) hs[j].push_back(l), hs[r].push_back(j);
		if(lst[i][a[i]]) for(int j = l; j <= r; j++) idl[l].push_back(++cnt);
		for(int j = r; j >= l; j--)	idr[r].push_back(++cnt);
		lst[i][a[i]] = i, ct[i][a[i]]++;
	}
	for(int i = 1; i <= V; i++) {
		if(i == a[n] || lst[n][i] == 0) continue;
		int l = lst[n][i] + 1, r = n;
		for(int j = l; j <= r; j++) {
			hs[j].push_back(l), hs[r].push_back(j);
			idl[l].push_back(++cnt);
		}
		reverse(idr[r].begin(), idr[r].end());
	}
	for(int i = 1; i <= V; i++) nxt[n + 1][i] = n + 1;
	for(int i = n; i >= 1; i--) {
		for(int j = 1; j <= V; j++) nxt[i][j] = nxt[i + 1][j];
		nxt[i][a[i]] = i;
	}
	for(int i = 1; i <= n; i++) {
		sort(hs[i].begin(), hs[i].end());
		hs[i].erase(unique(hs[i].begin(), hs[i].end()), hs[i].end());
        reverse(hs[i].begin(), hs[i].end());
	}
	dp[cnt + 1] = 1;
	for(int r = 1; r <= n; r++) {
		for(int j = 1; j <= V; j++) sm[r][j] ^= sm[r - 1][j];
		for(int l : hs[r]) {
			int nw = 0;
			for(int k = 1; k <= V; k++) {
				if(lst[r][k] < l) continue;
				int ll = nxt[l][k], rr = lst[r][k];
				int tot = sm[rr][k] ^ sm[ll][k];
				if(l != ll) tot ^= dp[gt(l, ll - 1)];
				if(r != rr) tot ^= dp[gt(rr + 1, r)];
				nw |= (1 << tot);
			}
			if(l == r) dp[gt(l, r)] = 1;
			else while(nw >> dp[gt(l, r)] & 1) dp[gt(l, r)]++;
			if(l != 1 && r != n && a[l - 1] == a[r + 1] && lst[r][a[r + 1]] == l - 1) sm[r + 1][a[r + 1]] ^= dp[gt(l, r)];
		}
	}
	while(q--) {
		int l, r, nw = 0, as = 0;
		scanf("%d%d", &l, &r);
		for(int k = 1; k <= V; k++) {
			if(lst[r][k] < l) continue;
			int ll = nxt[l][k], rr = lst[r][k];
			int tot = sm[rr][k] ^ sm[ll][k];
			if(l != ll) tot ^= dp[gt(l, ll - 1)];
			if(r != rr) tot ^= dp[gt(rr + 1, r)];
			nw |= (1 << tot);
		}
		if(l == r) as = 1;
		else while(nw >> as & 1) as++;
		if(as) printf("Toni\n");
		else printf("Jakov\n");
	}
	return 0;
}
```
