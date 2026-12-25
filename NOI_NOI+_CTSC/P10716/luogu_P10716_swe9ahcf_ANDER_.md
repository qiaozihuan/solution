**考察：Z 函数、失配树。**

首先考虑，对于一个询问 $(i,k)$，以及一段前缀 $s'$，怎么判定 $s'$ 合法。转换一下，若取出了最优的一些 $(l,r)$，均满足两两不交且 $s_{[l,r]} = s'$，怎么取能使询问的条件尽可能满足。

对于取 $(l,r)$ 的过程，发现贪心取当前可取的第一个与 $s'$ 相同的子串，总是不劣的。通过调整即可证明。

于是可以预处理出 $pos_{i,j}$ 表示对于前缀 $s_{[1,i]}$，按照上述方式取前 $j$ 个的右端点。那么对于询问 $(i,k)$，就转化为了求最长的 $s_{[1,i]}$ 的 border $s_{[1,j]}$ 满足 $pos_{j,k} \le i$。$s_{[1,j]}$ 的 border 个数就是询问答案，这是本题关键。

根据调和级数的结论，我们知道 $pos$ 的空间复杂度是 $O(n\ln n)$ 的。

暴力枚举 $i$ 维护 $pos_{i,j}$，使用 ST 表维护 Z 函数，通过二分可以做到 $O(n\ln n \log n)$。

对于前缀的 border 个数，可以转化为失配树上的深度。

于是有时空复杂度 $O(n\ln n \log n)$ 的实现。

::::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
// #define MSOD

using namespace std;
using ll = long long;

const int N = 2e5 + 5, M = 20;

int n, q;
int dep[N], Z[N][M], fa[N][M];
vector<int> pos[N];
string s;
int qry(int l, int r) {
	int k = __lg(r - l + 1);
	return max(Z[l][k], Z[r - (1 << k) + 1][k]);
}
void TEST() {
	cin>>n>>s;
	s = " " + s;
	Z[1][0] = n;
	for(int i = 2, j = 0, r = 0 ; i <= n ; i ++) {
		if(i <= r) Z[i][0] = min(Z[i - j + 1][0], r - i + 1);
		while(i + Z[i][0] <= n && s[1 + Z[i][0]] == s[i + Z[i][0]]) Z[i][0] ++;
		if(i + Z[i][0] - 1 >= r) r = i + Z[i][0] - 1, j = i;
	}
	for(int j = 1 ; (1 << j) <= n ; j ++) {
		for(int i = 1 ; i + (1 << j) - 1 <= n ; i ++) {
			Z[i][j] = max(Z[i][j - 1], Z[i + (1 << (j - 1))][j - 1]);
		}
	}
	for(int i = 1 ; i <= n ; i ++) {
		int t = n / i;
		pos[i].resize(t + 1);
		pos[i][1] = i;
		for(int j = 2 ; j <= t ; j ++) {
			int L = pos[i][j - 1] + 1, R = n;
			if(L > R || qry(L, R) < i) break;
			while(L < R) {
				int mid = (L + R) >> 1;
				if(qry(L, mid) >= i) R = mid;
				else L = mid + 1;
			}
			pos[i][j] = L + i - 1;
		}
	}
	dep[1] = 1;
	for(int i = 2, j = 0 ; i <= n ; i ++) {
		while(j && s[i] != s[j + 1]) j = fa[j][0];
		if(s[i] == s[j + 1]) j ++;
		fa[i][0] = j, dep[i] = dep[fa[i][0]] + 1;
	}
	for(int j = 1 ; j < 20 ; j ++) {
		for(int i = 1 ; i <= n ; i ++) {
			fa[i][j] = fa[fa[i][j - 1]][j - 1];
		}
	}
	cin>>q;
	while(q --) {
		int ps, k;
		cin>>ps>>k;
		if(k == 1) {
			cout<<1<<endl;
			continue;
		}
		int u = ps;
		for(int i = 19 ; i >= 0 ; i --) if(fa[u][i] * 2 > ps) u = fa[u][i];
		u = fa[u][0];
		if((int)pos[u].size() >= k + 1 && pos[u][k] && pos[u][k] <= ps) {
			cout<<dep[u]<<endl;
			continue;
		}
		for(int i = 19 ; i >= 0 ; i --) {
			if(fa[u][i] && ((int)pos[fa[u][i]].size() <= k || pos[fa[u][i]][k] == 0 || pos[fa[u][i]][k] > ps)) u = fa[u][i];
		}
		cout<<dep[fa[u][0]]<<endl;
	}
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
