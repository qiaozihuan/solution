提供一个比较好写的做法。

为了方便，将 $a_i$ 离散化。设 $f_{i,u}$ 为取出所有编号 $\le i$ 的车，最终停在 $u$ 的最少操作次数。考虑如何从 $f_{i-1}$ 转移到 $f_i$。我们需要从一个编号为 $i-1$ 的位置 $v$，途径所有编号为 $i$ 的位置，最终停在位置 $u$。记 $d(v,u)$ 为这一段路的最小距离，我们要求的 $f_{i,u}$ 就是 $\min_v\{d(v,u)+f_{i-1,v}\}$。

要从 $v$ 出发途径所有编号为 $i$ 的位置抵达 $u$，可能的最短路只有两种：

- 记 $\text{nxt}$ 为 $u$ 顺时针方向上下一个编号为 $i$ 的位置，从 $v$ 出发走最短路走到 $\text{nxt}$，再顺时针走到 $u$；
- 记 $\text{prv}$ 为 $u$ 逆时针方向上下一个编号为 $i$ 的位置，从 $v$ 出发走最短路走到 $\text{prv}$，再逆时针走到 $u$。

其中 $\text{nxt} \rightarrow u$ 和 $\text{prv} \rightarrow u$ 的距离是固定的，我们只需最小化 $\text{dis}(v,\text{nxt})+f_{i-1,v}$ 和 $\text{dis}(v,\text{prv})+f_{i-1,v}$。

在环上做这个东西过于恶心，考虑复制三份断环成链，对原本的每个位置 $v$，新建 $v,v-n,v+n$ 共三个位置，那么这时 $v$ 到 $x$ 的最短路长度就是 $|x-v|$。我们要最小化的是 $|x-v|+f_{i-1,v}$。把绝对值拆掉：

- 若 $x>v$，则 $|x-v|+f_{i-1,v}=f_{i-1,v}-v+x$，最小化 $f_{i-1,v}-v$ 即可；
- 若 $x<v$，则 $|x-v|+f_{i-1,v}=f_{i-1,v}+v-x$，最小化 $f_{i-1,v}+v$ 即可。

那么预处理出 $f_{i-1,v}-v$ 的后缀最小值和 $f_{i-1,v}+v$ 的前缀最小值，位置 $x$ 的 $|x-v|+f_{i-1,v}$ 的最小值可以用一段前缀拼一段后缀表示。双指针维护 $x$ 在编号为 $i-1$ 的位置中的位次，按上述方法转移即可。复杂度 $O(n \log n)$。实际上离散化也可以去掉，但没这必要。

:::success[Code]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN = 1e6 + 10;
const ll INF = 0x3f3f3f3f3f3f3f3f;
vector <int> idx[MAXN];
int pos[MAXN * 3], n;
ll a[MAXN], b[MAXN], f[MAXN], val[MAXN], g[MAXN * 3], pre[MAXN * 3], suf[MAXN * 3];
int get_dis(int u, int v){
	return (v - u + n) % n;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++){
		cin >> a[i];
		b[i] = a[i];
	}
	sort(b + 1, b + n + 1);
	int len = unique(b + 1, b + n + 1) - b - 1;
	for (int i = 1; i <= n; i++){
		a[i] = lower_bound(b + 1, b + len + 1, a[i]) - b;
		idx[a[i]].push_back(i);
	}
	idx[0].push_back(1);
	for (int i = 1; i <= len; i++){
		int k = idx[i - 1].size();
		for (int j = 1; j <= k; j++){
			pos[j] = idx[i - 1][j - 1] - n;
			pos[j + k] = idx[i - 1][j - 1];
			pos[j + 2 * k] = idx[i - 1][j - 1] + n;
			g[j] = g[j + k] = g[j + 2 * k] = f[idx[i - 1][j - 1]];
		}
		pre[0] = suf[3 * k + 1] = INF;
		for (int j = 1; j <= 3 * k; j++){
			pre[j] = min(pre[j - 1], g[j] - pos[j]);
		}
		for (int j = 3 * k; j >= 1; j--){
			suf[j] = min(suf[j + 1], g[j] + pos[j]);
		}
		int cur = 1;
		for (int u : idx[i]){
			while (cur <= 3 * k && pos[cur] <= u){
				cur++;
			}
			val[u] = min(pre[cur - 1] + u, suf[cur] - u);
		}
		for (int j = 0; j < (int)idx[i].size(); j++){
			int u = idx[i][j];
			int nxt = idx[i][(j + 1) % idx[i].size()];
			int prv = idx[i][(j - 1 + idx[i].size()) % idx[i].size()];
			f[u] = min(val[nxt] + get_dis(nxt, u), val[prv] + get_dis(u, prv));
		}
	}
	ll ans = INF;
	for (int u : idx[len]){
		ans = min(ans, f[u]);
	}
	cout << ans << "\n";
	return 0;
}
```

:::
