下面认为 $a$ 按照升序排序。

### 第一问

可以视作 Dylan 可以任选 $a_i,a_j$ 合并，或终止合并过程将剩下的 $a_i$ 全放到最后。

特判存在 $a_i = 0$ 的情况。

- 对 $a_i$ 均为 $0$ 的情况，显然尽可能合并能够得到尽可能短的全 $0$ 序列。
- 对 $a_i$ 不全为 $0$ 的情况，先将 $a_i=a_j$ 的对全部合并成 $0$。
  - 如果合并完相等对后，剩下的都是 $0$，那就按照 $a_i$ 均为 $0$ 做。
  - 否则，直接中止合并过程，保留尽可能多的 $0$。

接下来考虑 $a_i\neq 0$ 的情况。

考虑直接贪心。每次对当前剩下的 $a_i$，取出 $z = \min a_x\oplus a_y$ 以及 $m = \min a_i$。

- 若 $z>m$，则终止合并更优。
- 若 $z<m$，则 $a_x,a_y$ 合并得到 $z$ 更优。
- 若 $z=m$，由 $a_i\neq 0$ 可知将 $a_x, a_y$ 合并可以给答案加入 $z, m$ 各一次，也更优。

于是根据 $z,m$ 的大小关系决策即可。

现在唯一的问题在于如何维护 $z$。有结论：对排序后的 $a$，有 $\min a_x\oplus a_y = \min a_x\oplus a_{x + 1}$，即只需要考虑相邻两项的异或值。

:::info[Proof]
对存在 $a_i = a_j$ 的情况，结论显然成立。

对剩下的情况，考虑反证。若 $a_x\oplus a_y = z<\min a_i\oplus a_{i + 1}$，且有 $x = y-c, c>1$。将 $a_i$ 转为二进制补足 $30$ 位，视作一个 01 串，则 $t = \text{LCP}(a_x, a_y)\ge \max \text{LCP}(a_i, a_{i + 1})$。考虑 $a_{x, t + 1} \neq a_{y, t + 1}$，此时必然有 $a_{x, t + 1} = a_{x + 1, t + 1}$ 或 $a_{y, t + 1} = a_{y - 1, t + 1}$，否则 $x, y$ 应该相邻。而此时就有 $\text{LCP}(a_i, a_{i + 1})>t$，矛盾。于是得证。
:::

所以上 `std::set` 维护一下相邻两项的异或值就可以了。

复杂度 $\Omicron(n\log n)$。

### 第二问

考虑 $a_1, a_n$ 的第一个不同位。若这一位不是 $a_n$ 的最高位或不存在不同位，则出现任何合并操作对 Sirus 来说都是不优的，因为 Dylan 一定可以合并出一个消掉了最高位的数。

现在将 $a_i$ 按照最高不同位（下简称 $c$）分成两类。由于这是最大值最高位，Sirus 希望这一位能被迫合并出尽可能多。于是将这两类直接分为 $S_1,S_2$，这样 $c$ 在合并时就一定会被合并出来。

由于 Dylan 必须先尽可能合并，于是这一方案合并出的 $c$ 就是最多的。由于同类放在不同 $S$ 中，Dylan 一定会优先将它们合并而得到没有 $c$ 的数，故不存在其他方案使得 $c$ 合并出来的数量与其相同。于是这种方案对 Sirus 来说就是最优的。

考虑 Dylan 怎么做，将 $S_1$ 中的数插入一个 01trie $T_1$ 中，$S_2$ 插入 $T_2$ 中，考虑每一次合并，在 $T_1, T_2$ 上走，每次尽可能都走 $0$ 或都走 $1$，如果不行再考虑走一个 $0$ 一个 $1$，这样每次走出来的数 $x\oplus y$ 一定是相对 $x, y$ 而言最优的。由于合并的顺序任意，对走出来的数排个序就可以了。最后再把多余的数从小到大扔进去。

复杂度 $\Omicron(n\log V)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn = 1000007, p = 1e9 + 7;
int n, a[maxn], b[maxn];
int pre[maxn], nxt[maxn], HD, TL;
vector<int> R;
struct Node {
	int v, i;
	friend bool operator < (Node a, Node b) {
		if (a.v == b.v) return a.i < b.i;
		else return a.v < b.v;
	}
}; 
set<Node> st;
void ups(int &a, int b) {
	a = (a + b >= p) ? (a + b - p) : (a + b); 
}
void del(int x) {
	st.erase(Node{a[x] ^ a[nxt[x]], x});
	if (nxt[x] != TL) st.erase(Node{a[nxt[x]] ^ a[nxt[nxt[x]]], nxt[x]});
	if (x != HD) st.erase(Node{a[pre[x]] ^ a[x], pre[x]});
	if (nxt[x] != TL && x != HD) st.insert(Node{a[pre[x]] ^ a[nxt[nxt[x]]], pre[x]});
	nxt[pre[x]] = nxt[nxt[x]];
	if (nxt[x] == TL) TL = pre[x];
	pre[nxt[nxt[x]]] = pre[x];
	if (x == HD) HD = nxt[nxt[x]];
}
void solve1(void) {
	R.clear();
	if (a[1] == 0) {
		if (a[n] == 0) {
			for (int i = 1; i <= n; i += 2) R.emplace_back(0); 
		} else {
			int cnt = 0;
			for (int i = n; i >= 1; i--) {
				if (a[i] == 0) R.emplace_back(0);
				else if (i != 1 && a[i] == a[i - 1]) {
					a[i] = a[i - 1] = -1;
					R.emplace_back(0);
				} else if (a[i] != -1) R.emplace_back(a[i]), cnt++;
			}
			if (!cnt) {
				for (int i = 1; i <= n; i++) {
					if (a[i] == 0) R.pop_back(), cnt++;
				}
				for (int i = 1; i <= cnt; i += 2) R.emplace_back(0);
			}
			sort(R.begin(), R.end());
		}
		return;
	}
	st.clear();
	for (int i = 1; i <= n; i++) {
		if (i != n) st.insert(Node{a[i] ^ a[i + 1], i});
		pre[i] = i - 1, nxt[i] = i + 1;
	}
	nxt[0] = 1, pre[n + 1] = n;
	HD = 1, TL = n;
	int siz = n;
	Node z;
	for (; siz; ) {
		if (siz == 1) z = {2000000000, -1};
		else z = *st.begin();
		if (z.v <= a[HD]) {
			del(z.i);
			R.emplace_back(z.v);
			siz -= 2;
		} else break;
	}
	for (int u = HD; u && u <= n; u = nxt[u]) {
		R.emplace_back(a[u]);
		if (u == TL) break;
	}
}
namespace T2 {
int nxt[maxn * 15][2], sz1[maxn * 15], sz2[maxn * 15], exi[maxn * 15], cnt;
int to[maxn], w[maxn], ent;
bool vis[maxn];
void insert(int x, int id, int *siz) {
	int u = 0, ch;
	for (int i = 29; i >= 0; i--) {
		ch = (x >> i & 1);
		if (!nxt[u][ch]) nxt[u][ch] = ++cnt;
		u = nxt[u][ch], siz[u]++;
	}
	to[++ent] = exi[u], exi[u] = ent, w[ent] = id;
}
void solve2(void) {
	R.clear();
	if (b[1] == b[n]) {
		for (int i = 1; i <= n; i++) R.emplace_back(b[i]);
		return;
	}
	int dep = __lg(b[1] ^ b[n]), c1 = 0, c2 = 0;
	if (dep != __lg(b[n])) {
		for (int i = 1; i <= n; i++) R.emplace_back(b[i]);
		return;
	}
	for (int i = 0; i <= cnt; i++) sz1[i] = sz2[i] = exi[i] = nxt[i][0] = nxt[i][1] = 0;
	cnt = ent = 0;
	for (int i = 1; i <= n; i++) {
		if (b[i] >> dep & 1) insert(b[i], i, sz2), c2++;
		else insert(b[i], i, sz1), c1++;
		vis[i] = 0;
	}
	for (int i = 1; i <= min(c1, c2); i++) {
		int u = 0, v = 0, cur = 0, tu, tv;
		for (int j = 29; j >= 0; j--) {
			if (sz1[nxt[u][0]] && sz2[nxt[v][0]]) tu = tv = 0;
			else if (sz1[nxt[u][1]] && sz2[nxt[v][1]]) tu = tv = 1;
			else if (sz1[nxt[u][0]]) tu = 0, tv = 1;
			else tu = 1, tv = 0;
			u = nxt[u][tu], v = nxt[v][tv];
			sz1[u]--, sz2[v]--;
			cur = (cur << 1) | (tu ^ tv); 
		}
		vis[w[exi[u]]] = vis[w[exi[v]]] = 1;
		exi[u] = to[exi[u]], exi[v] = to[exi[v]];
		R.emplace_back(cur);
	}
	sort(R.begin(), R.end());
	for (int i = 1; i <= n; i++) {
		if (!vis[i]) R.emplace_back(b[i]);
	}
}
}
int main(void) {
	//freopen("data.in", "r", stdin);
	//freopen("data.out", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0);
	
	int T = 1, res = 0;
	cin >> T;
	for (; T--; ) {
		cin >> n;
		for (int i = 1; i <= n; i++) cin >> a[i];
		sort(a + 1, a + 1 + n);
		memcpy(b + 1, a + 1, sizeof(int) * n);
		res = 0, solve1();
		for (int i = 0; i < R.size(); i++) {
			ups(res, (R[i] + 1) * 1ll * (i + 1) % p);
		}
		cout << res << " ";
		res = 0, T2::solve2();
		for (int i = 0; i < R.size(); i++) {
			ups(res, (R[i] + 1) * 1ll * (i + 1) % p);
		}
		cout << res << "\n";
	} 
	
	return 0;
}
```
:::
