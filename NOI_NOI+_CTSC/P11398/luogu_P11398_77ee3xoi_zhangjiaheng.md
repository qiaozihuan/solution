## 思路

一个下标 $i$ 的权值是其前缀众数与 $a_i$ 的乘积，因为带修，所以这个东西基本上做不了。注意到 $\sum k \leq 5\times 10^7$，所以可以直接枚举答案。

题意转化为求右边连续一段的前缀众数，首先可以考虑分块，可以做到 $O((n + m) \sqrt n +\sum k)$，注意到是右边的连续一段，我们希望当答案 $k_0$ 较大的时候从块头开始的重算更长一些，小的更短一些，而不是类似分块的均摊平衡复杂度。所以考虑倍增分块，重算次数为 $\cfrac{k}{k_0}$，重算的长度为 $2^{\log k}$，所以均摊复杂度为 $O((n + m) \log n + \sum k)$。

## 代码

```cpp
const int N = 3e5 + 20;
int T, n, m;
int a[N], b[N], cnt, w[N];
int L[N], R[N], h[N], s[30][N], bel[N], num[N];
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("data.in","r",stdin);
        freopen("data.out","w",stdout);
    #endif
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	cin >> T >> n >> m;
	for(int i = 1; i <= n; ++i) cin >> a[i] >> b[i]; 
	int cnt = log2(n) + 1, now = n, base = 1;
	while(now >= 1){
		R[cnt] = now;
		L[cnt] = max(1ll, now - base + 1);
		now -= base;
		base <<= 1, cnt--; 
	}
	cnt = log2(n) + 1;
	for(int i = 1; i <= cnt; ++i){
		for(int j = 1; j <= n; ++j) s[i][j] = s[i - 1][j];
		int zh = h[i - 1], ct = s[i - 1][h[i - 1]];
		for(int j = L[i]; j <= R[i]; ++j){
			bel[j] = i;
			s[i][b[j]] += a[j];
			if((s[i][b[j]] > ct) || (s[i][b[j]] >= ct && b[j] > zh)) zh = b[j], ct = s[i][b[j]]; 
		}
		h[i] = zh;
	}
	for(int _ = 1, op, x, y, q; _ <= m; ++_){
		cin >> op;
		if(op == 1){
			cin >> x >> y;
			for(int i = bel[x]; i <= cnt; ++i){
				s[i][b[x]] += y; 
				if(s[i][b[x]] > s[i][h[i]] || (s[i][b[x]] >= s[i][h[i]] && b[x] > h[i])) h[i] = b[x]; 
			}
			a[x] += y;
		}
		else{
			cin >> q;
			int res = 0;
			for(int i = cnt - 1; i >= 0; --i){
				int zh = h[i];
				for(int j = L[i + 1]; j <= R[i + 1]; ++j){
					num[b[j]] += a[j];
					if(s[i][b[j]] + num[b[j]] > s[i][zh] + num[zh] || (s[i][b[j]] + num[b[j]] >= s[i][zh] + num[zh] && b[j] > zh)) zh = b[j];
					w[j] = zh;
				}
				int flag = 0;
				for(int j = R[i + 1]; j >= L[i + 1]; --j){
					res ^= a[j] * w[j];
					if(res == q){
						cout << n - j + 1 << '\n';
						flag = 1;
						break;
					}
				}
				for(int j = L[i + 1]; j <= R[i + 1]; ++j) num[b[j]] = 0;
				if(flag == 1) break;
			}
		}
	}
	return 0;
}
```
