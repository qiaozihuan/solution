题意够直白了，不再赘述。
## 思路
看数据范围就可以知道妥妥的状压 DP。

目标是收集宝物，所以 DP 的状态与点无关。设 $dp_{i,j,k}$ 为当前收集状态、当前在哪个宝物的位置、用了几次神器。

可以轻松得到状态转移方程：设下一步的状态为 $i,v,k$，这一步的状态为 $i-2^{v-1},u,k$，$dp_{i,v,k} = \min(dp_{i,v,k},dp_{i-2^{v-1},u,k},dp_{i-2^{v-1},u,k-1})$。

然后初始化就是把不需要前置宝物的状态设为起点到这个点状态。如果可以使用神器，则使用一次神器，然后赋为 $0$。

目前获得了最优解！
## AC 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define gc getchar_unlocked
#define pc putchar_unlocked
#define ds(x) (x == ' ' || x == '\n' || x == '\r')
namespace G {
	template<typename T> inline void Reading(T &in) {
		in = 0;
		bool bo = false;
		char ch = gc();
		while (!isdigit(ch)) {
			if (ch == '-')
				bo = !bo;
			ch = gc();
		}
		while (isdigit(ch))
			in = (in << 1) + (in << 3) + (ch ^ 48), ch = gc();
		if (bo)
			in = -in;
	}
	template<typename T> inline void Writing(T out) {
		static char op[25];
		int top = 0;
		if (out < 0) {
			pc('-');
			do
				op[++top] = -(out % 10) + 48, out /= 10;
			while (out);
		} else
			do
				op[++top] = out % 10 + 48, out /= 10;
			while (out);
		while (top)
			pc(op[top--]);
	}
	struct Srr {
		Srr operator >> (int &in) {
			Reading(in);
			return {};
		}
		Srr operator >> (char &ch) {
			ch = gc();
			while (ds(ch))
				ch = gc();
			return {};
		}
		Srr operator >> (string &s) {
			char ch = gc();
			s = "";
			while (ds(ch))
				ch = gc();
			for (; !(ds(ch) || ch == EOF);)
				s.push_back(ch), ch = gc();
			return {};
		}
	} in;
	struct Sww {
		Sww operator << (const int out) {
			Writing(out);
			return {};
		}
		Sww operator << (const char ch) {
			pc(ch);
			return {};
		}
		Sww operator << (const string s) {
			for (int i = 0; i < s.size(); i++)
				pc(s[i]);
			return {};
		}
	} out;
}
using namespace G;
int n, m, K, s, a[10], p[15], M, st, dp[1 << 13][13][15], dis[205][205], A[15], state[15];
signed main() {
	in >> n >> m >> K >> s;
	for (int i = 1; i <= s; i++) {
		int tmp;
		in >> tmp;
		while (tmp--) {
			int id;
			in >> id;
			A[i] |= (1 << --id);
		}
	}
	for (int i = 1; i <= s; i++)
		in >> a[i];
	for (int i = 1; i <= m; i++)
		in >> p[i];
	in >> M;
	memset(dis, 0x3f, sizeof(dis)), memset(dp, 0x3f, sizeof(dp));
	for (int i = 1; i <= n; i++)
		dis[i][i] = 0;
	while (M--) {
		int u, v, w;
		in >> u >> v >> w;
		dis[u][v] = dis[v][u] = min(dis[u][v], w);
	}
	for (int i = 1; i <= m; i++) {
		int tmp;
		in >> tmp;
		while (tmp--) {
			int id;
			in >> id;
			state[i] |= (1 << --id);
		}
	}
	in >> st;
	for (int k = 1; k <= n; k++)
		for (int i = 1; i <= n; i++)
			for (int j = 1; j <= n; j++)
				dis[i][j] = min(dis[i][j], dis[i][k] + dis[k][j]);
	for (int i = 1; i <= m; i++) {
		if (state[i])
			continue;
		dp[1 << i - 1][i][0] = dis[st][p[i]];
		if (K)
			dp[1 << i - 1][i][1] = 0;
	}
	for (int i = 0; i < (1 << m); i++)
		for (int j = i; j; j -= j & (-j))
			for (int k = i - (j & (-j)); k; k -= k & (-k)) {
				int v = __builtin_ctz(j) + 1, u = __builtin_ctz(k) + 1; //获取位，__builtin_ctz返回二进制下末尾0的个数
				if ((i & state[v]) ^ state[v])
					continue;
				int cnt = 0;
				for (int l = 1; l <= s; l++)
					if ((A[l] & (i ^ (1 << v - 1))) == A[l])
						cnt += a[l];
				for (int l = 0; l <= K + cnt; l++) {
					dp[i][v][l] = min(dp[i][v][l], dp[i ^ (1 << v - 1)][u][l] + dis[p[u]][p[v]]);
					if (l < K + cnt)
						dp[i][v][l + 1] = min(dp[i][v][l + 1], dp[i ^ (1 << v - 1)][u][l]);
				}
			}
	int ans = INT_MAX;
	for (int i = 1; i <= m; i++)
		for (int j = 0; j < 15; j++)
			ans = min(ans, dp[(1 << m) - 1][i][j]);
	out << ans;
	return 0;
}
```
