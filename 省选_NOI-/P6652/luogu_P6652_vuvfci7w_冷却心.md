宝宝题。

一个 trivial 的 $O(n^3)$ 区间 dp 是，记 $f_{l,r}$ 表示从原串操作到只剩子串 $[l,r]$ 的最小操作次数，转移考虑预处理出 $\text{next}_{l,r}$ 表示 $r$ 往后最多能扩展多少长度使得扩展的部分是 $[l,r]$ 的子串，$\text{prev}_{l,r}$ 同理，则有：

$$f_{l,r} \gets f_{l,r+k}+1,\forall 1\le k\le \text{next}_{l,r},\\f_{l,r} \gets f_{l- k,r}+1,\forall 1\le k\le \text{prev}_{l,r}.$$

预处理 $\text{next},\text{prev}$ 可以做到 $O(n^2)$，以前者为例，先 $O(n^2)$ 预处理出 $\text{lcp}(i,j)$ 表示后缀 $i$ 和后缀 $j$ 的 LCP，那么 $\text{next}_{l,r}=\max(\text{next}_{l+1,r},\min(r-l+1,\text{lcp}(l,r+1)))$。

注意到每次转移的 $k$ 越大一定不劣。所以每次直接取 $k=\text{next}_{l,r}/\text{prev}_{l,r}$ 即可，时间复杂度 $O(n^2)$。证明简单，考虑连续的两次扩展操作，如果操作的是同一侧，显然第一次越长不劣。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uin unsigned int
using namespace std;
const int N = 5e3 + 10;
char S[N], T[N]; int n, m;

short lcp[N][N], lcs[N][N], nxt[N][N], pre[N][N];
int F[N][N];


int main() {
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> (S + 1) >> (T + 1); n = strlen(S + 1), m = strlen(T + 1);
	memset(F, 0x3f, sizeof F);
	for (int i = n; i >= 1; i --) for (int j = n; j >= i; j --) {
		if (S[i] == S[j]) lcp[i][j] = lcp[i + 1][j + 1] + 1;
        nxt[i][j] = max(nxt[i + 1][j], min((short)(j - i + 1), lcp[i][j + 1]));
    }
	for (int i = 1; i <= n; i ++) for (int j = 1; j <= i; j ++) {
		if (S[i] == S[j]) lcs[i][j] = lcs[i - 1][j - 1] + 1;
        pre[i][j] = max(pre[i - 1][j], min((short)(i - j + 1), lcs[i][j - 1]));
    }
	for (int i = 1; i <= n; i ++) for (int j = n; j >= i; j --) {
		if (i == 1 && j == n) { F[i][j] = 0; continue; }
		if (nxt[i][j]) F[i][j] = min(F[i][j], F[i][j + nxt[i][j]] + 1);
		if (pre[j][i]) F[i][j] = min(F[i][j], F[i - pre[j][i]][j] + 1);
	}
    int Ans = 1e9;
    for (int i = 1; i <= n - m + 1; i ++) {
        bool flag = true;
        for (int j = 1; j <= m; j ++) flag &= (S[i + j - 1] == T[j]);
        if (flag) Ans = min(Ans, F[i][i + m - 1]);
    } cout << (Ans > 1e7 ? -1 : Ans) << "\n";
	return 0;
}
```
