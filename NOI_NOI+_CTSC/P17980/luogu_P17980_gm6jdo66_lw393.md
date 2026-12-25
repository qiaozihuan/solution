显然需要进行 DP。

我们先进行暴力转移，设 $f_{i,j,p}, g_{i,j,p}$ 分别表示左边的做了前 $i$ 个任务，右边的做了前 $j$ 项任务，$f$ 表示左边的在 $A_i$，右边的在 $p$，$g$ 同理定义：

$$
f_{i+1,j,p'} = \min_{p} (f_{i,j,p}+\max(|A_{i+1}-A_i|+1, |p'-p|))\\
g_{i,j+1,p'} = \min_{p}(f_{i,j,p}+\max(|B_{j+1}-B_j| + 1, |p'-p|))\\
f_{i+1,j,p'} = \min_p (g_{i,j,p} + \max(|A_{i+1}-p| + 1,|B_j-p'|))\\
g_{i,j+1,p'} = \min_p (f_{i,j,p}+\max(|A_i-p'|,|B_{j+1}-p|+1))\\
f_{i+1,j+1,B_{j+1}}= g_{i+1,j+1,A_{j+1}}= \min_{p}(\min(f_{i,j,p}+\max(|A_i-A_{i+1}|, |B_{j+1}-p|), g_{i,j,p}+\max(|B_j-B_{j+1}|,|A_{i+1}-p|))+1
$$

观察式子，发现前面两个转移中的 $\max$ 可以直接分类，对于 $|p-p'| > |A_{i+1},A_i|+1$ 的直接前后缀转移把绝对值拆了，否则就可以直接滑动窗口。

再看中间那两个 $f\to g, g\to f$ 的转移，还是分类看哪边大，假设我在做第三种转移：这个直接对 $|A_{i+1}-p|$ 的每种值都维护 $f$ 的最小值，这个时候在值域上扫前缀最小值，后缀上扫后缀加下标值后的后缀最小值即可转移。

第五种转移直接暴力即可。

做到 $O(nab)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf = 0x3f3f3f3f3f3f3f3f;
void solve() {
	int n, a, b; cin >> n >> a >> b;
	vector<vector<vector<int> > > f(a + 1, vector<vector<int> >(b + 1, vector<int>(n + 1, inf)));
	auto g = f;
	vector<int> A(a + 1), B(b + 1);
	for(int i = 1; i <= a; i++) cin >> A[i];
	for(int i = 1; i <= b; i++) cin >> B[i];
	auto calc1 = [&](vector<int> &S, vector<int> &T, int l1, int r1, int l2, int r2, int d) {
		if(l2 > r2) return;
		vector<int> pre(n + 1), suf(n + 2);
		pre[0] = inf;
		for(int i = 1; i <= n; i++) {
			pre[i] = pre[i - 1];
			if(l1 <= i && i <= r1 && S[i] < inf)
				pre[i] = min(pre[i], S[i] - i);
		}
		suf[n + 1] = inf;
		for(int i = n; i >= 1; i--) {
			suf[i] = suf[i + 1];
			if(l1 <= i && i <= r1 && S[i] < inf)
				suf[i] = min(suf[i], S[i] + i);
		}
		deque<int> dq; int now = l1 - 1;
		for(int i = l2; i <= r2; i++) {
			int R = min(r1, i + d);
			while(now < R) {
				now++; if(S[now] >= inf) continue;
				while(!dq.empty() && S[dq.back()] >= S[now]) dq.pop_back();
				dq.push_back(now);
			} int L = max(l1, i - d);
			while(!dq.empty() && dq.front() < L) dq.pop_front();
			if(!dq.empty()) T[i] = min(T[i], S[dq.front()] + d);
			if(i - d - 1 >= l1) T[i] = min(T[i], pre[i - d - 1] + i);
			if(i + d + 1 <= r1) T[i] = min(T[i], suf[i + d + 1] - i);
		}		
	};
	auto calc2 = [&](vector<int> &S, vector<int> &T, int l1, int r1, int l2, int r2, int p, int q) {
		if(l2 > r2) return;
		vector<int> min1(n + 1, inf), min2(n + 1, inf);
		for(int i = l1; i <= r1; i++) {
			if(S[i] >= inf) continue; int c = abs(i - p) + 1;
			min1[c] = min(min1[c], S[i]); min2[c] = min(min2[c], S[i] + c);
		}
		vector<int> pre(n + 1); pre[0] = inf;
		for(int i = 1; i <= n; i++) pre[i] = min(pre[i - 1], min1[i]);
		vector<int> suf(n + 2); suf[n + 1] = inf;
		for(int i = n; i >= 1; i--) suf[i] = min(suf[i + 1], min2[i]);
		for(int i = l2; i <= r2; i++) {
			int d = abs(q - i);
			T[i] = min({T[i], pre[d] + d, suf[d + 1]});
		}
	};
	f[1][1][n] = g[1][1][1] = 1;
	for(int i = 1; i <= a; i++)
		for(int j = 1; j <= b; j++) {
			if(i < a) { calc1(f[i][j], f[i + 1][j], A[i] + 1, n, A[i + 1] + 1, n, abs(A[i] - A[i + 1]) + 1); }
			if(j < b) { calc2(f[i][j], g[i][j + 1], A[i] + 1, n, 1, B[j + 1] - 1, B[j + 1], A[i]); }
			if(j < b) { calc1(g[i][j], g[i][j + 1], 1, B[j] - 1, 1, B[j + 1] - 1, abs(B[j] - B[j + 1]) + 1); }
			if(i < a) { calc2(g[i][j], f[i + 1][j], 1, B[j] - 1, A[i + 1] + 1, n, A[i + 1], B[j]); }
			if(i < a && j < b && A[i + 1] < B[j + 1]) {
				int minn = inf;
				for(int k = A[i] + 1; k <= n; k++)
					minn = min(minn, f[i][j][k] + max(abs(A[i] - A[i + 1]), abs(k - B[j + 1])) + 1);
				for(int k = 1; k < B[j]; k++)
					minn = min(minn, g[i][j][k] + max(abs(k - A[i + 1]), abs(B[j] - B[j + 1])) + 1);
				f[i + 1][j + 1][B[j + 1]] = min(f[i + 1][j + 1][B[j + 1]], minn);
				g[i + 1][j + 1][A[i + 1]] = min(g[i + 1][j + 1][A[i + 1]], minn);
			}
		}
	cout << min(*min_element(f[a][b].begin(), f[a][b].end()), *min_element(g[a][b].begin(), g[a][b].end()));
}

signed main() {
	ios::sync_with_stdio(false);
	ios_base::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	// For Problem with file IO
	// #ifndef CPH
	//   freopen(".in", "r", stdin);
	//   freopen(".out", "w", stdout);
	// #endif
	int t = 1;
	// cin >> t;
	while(t--) {
		solve();
	}
	return 0;
}
```
