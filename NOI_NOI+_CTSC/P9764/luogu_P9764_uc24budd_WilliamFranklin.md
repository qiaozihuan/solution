感觉不太应该是紫，蓝更为合理。只是菜菜的我比较菜，没有想到最后一步。

### Solution

对于所有的绳子，我们都保留第一段和最后一段，长度记为 $l_i$ 和 $r_i$。那么考虑如何判断一个 $d$ 是否合法。套路的，将我们在值域建点，具体的，将 $l_i$ 向 $d-r_i$ 连一条有向边。那么问题就转化成了求这个图的欧拉路径。

但这个 check 的时间复杂度为 $O(n)$。也就是我们只能检查很少的 $d$。考虑我们先将所有 $l_i$ 从小到大排序，那么对于一个固定的 $d$，$l_i$ 所对应的 $r$ 将会是单调递增的。而且一共会去掉 $1$ 个 $l$，$1$ 个 $r$。我们称 $l_1,l_2$ 分别表示 $l$ 中的最小值和次小值，$r_n,r_{n - 1}$ 分别表示 $r$ 中的最大值和次大值。那么显然 $d \in \{l_1 + r_n, l_1 + r_{n-1}, l_2 + r_n, l_2 + r_{n - 1}\}$。所以只需要 check 这四种值即可。

时间复杂度 $O(n)$。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define x first
#define y second
#define mp(Tx, Ty) make_pair(Tx, Ty)
#define For(Ti, Ta, Tb) for(auto Ti = (Ta); Ti <= (Tb); Ti++)
#define Dec(Ti, Ta, Tb) for(auto Ti = (Ta); Ti >= (Tb); Ti--)
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
const int N = 1e5 + 5;
int n, s[N], m;
int l[N], r[N];
pair<int, int> a[N];
int len = -1; 
int h[N * 2], e[N], ne[N], w[N], idx;
int in[N * 2], out[N * 2];
int fa[N * 2];
void add(int a, int b, int c) {
	e[idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx++;
}
int find(int x) {
	if (fa[x] == x) return fa[x];
	fa[x] = find(fa[x]);
	return fa[x];
}
void U(int x, int y) {
	fa[find(y)] = find(x);
}
vector<int> ans;
void euler(int x) {
	for (int i = h[x]; ~i; i = h[x]) {
		h[x] = ne[i];
		int j = e[i];
		euler(j);
		ans.push_back(w[i]);
	} 
}
void work(int d) {
	if (len != -1 && len != d) return; 
//	cerr << 222 << ' ' << d << '\n';
	vector<int> V;
	For(i, 1, n) V.push_back(a[i].x), V.push_back(d - a[i].y);
	sort(range(V));
	V.erase(unique(range(V)), V.end());
	memset(h, -1, sizeof(h));
	memset(in, 0, sizeof(in));
	idx = 0;
	int m = V.size();
//	cerr << "m: " << m << '\n';
	For(i ,1, m) out[i] = in[i] = 0;
	For(i, 1, m) fa[i] = i;
	For(i, 1, n) {
		int X = lower_bound(range(V), a[i].x) - V.begin() + 1;
		int Y = lower_bound(range(V), d - a[i].y) - V.begin() + 1;
		add(X, Y, i);
		U(X, Y);
//		cerr << X << ' ' << Y << ' ' << i << '\n';
		out[X]++, in[Y]++;
	}
	int S = 0, T = 0; 
	For(i, 1, m) {
		if (in[i] == out[i]) continue;
		if (in[i] == out[i] - 1) {
			if (S) return;
			S = i;
		} else if (in[i] == out[i] + 1) {
			if (T) return;
			T = i;
		} else return;
	}
//	cerr << 333 << '\n';
	if (!S && !T) S = 1;
//	cerr << S << ' ' << T << '\n';
//	For(i ,1, m) cerr << fa[i] << ' ';
//	cerr << '\n';
	For(i, 1, m) fa[i] = find(i);
	For(i, 2, m) if (fa[i] != fa[i - 1]) return;
	ans.clear();
	euler(S);
	cout << "Yes\n";
	reverse(range(ans));
	for (auto i : ans) cout << i << ' ';
	exit(0);
}
int main() {
	//assert(freopen("rope.in", "r", stdin));
	//assert(freopen("rope.out", "w", stdout));
	cin.tie(nullptr)->sync_with_stdio(false);
	cin >> n;
	For(i, 1, n) {
		cin >> m >> s[i];
		int last = 0;
		For(j, 1, m) {
			int x;
			cin >> x;
			if (j == 1) l[i] = x;
			if (j == m) r[i] = s[i] - x;
			if (j > 1) {
				if (len == -1) len = x - last;
				else {
					if (len != x - last) {
						cout << "No\n";
						return 0;
					}
				}
			}
			last = x;
		}
		a[i] = mp(l[i], r[i]);
	}
//	cerr << 111 << '\n';
//	For(i, 1, n) cout << a[i].x << ' ' << a[i].y << '\n';
	if (n == 1) {
		cout << "Yes\n1";
		return 0;
	}
	sort(l + 1, l + n + 1), sort(r + 1, r + n + 1);
	work(l[1] + r[n]);
	work(l[1] + r[n - 1]);
	work(l[2] + r[n]);
	work(l[2] + r[n - 1]);
	cout << "No\n";
	return 0;
}
```
:::
