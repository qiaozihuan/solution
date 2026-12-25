如果这道题可以离线，那么直接模拟就做完了。

考虑怎么转到在线，发现我们可以只记录 $m$ 天的修改的人的信任的人的集合，时间复杂度 $\mathcal{O}(UD+QD)$ 空间复杂度 $\mathcal{O}(UD)$。空间复杂度过大，无法通过。

发现其实有很多位置的数是没必要记录的，因为有效的信任对只有 $\mathcal{O}(M)$ 个，所以我们可以转为对每个萨满开一个数据结构来维护每一个时间点的信任的萨满集合，不难发现一颗动态开点线段树可以满足我们的需求。

现在的时间复杂度为 $\mathcal{O}(M \log M + QD \log M)$，空间复杂度为 $\mathcal{O}(M \log M)$，但由于常数过大仍然无法通过。

注意到存在很多在一段后缀存在的信任对，可以将这些信任对单独拎出来，直接二分统计，就可以通过了，线段树点数要开到 $6 \times 10^6$ 左右。

```cpp
#include <bits/stdc++.h>
using namespace std;

bool stB;

void debug(const char *msg, ...) {
#ifdef CLESIP
    va_list arg;
    static char pbString[512];
    va_start(arg,msg);
    vsprintf(pbString,msg,arg);
    cerr << "[DEBUG] " << pbString << "\n";
    va_end(arg);
#endif    
}

const int N = 1e5 + 10;
const int SEG_SIZE = 5.9e6;
int n, m, k, q, a[N], v[N], s1[510], s2[510];
vector<pair<int, int>> evt[N]; 
vector<pair<int, int>> suf[N];

int cnt, lc[SEG_SIZE], rc[SEG_SIZE], rt[N];
vector<int> cargo[SEG_SIZE];

void insert(int &x, int l, int r, int ql, int qr, int k) {
	if (!x) x = ++ cnt, assert(cnt < SEG_SIZE);
	if (ql <= l && r <= qr) {
		cargo[x].push_back(k);
		return;
	}
	int mid = (l + r) >> 1;
	if (ql <= mid) insert(lc[x], l, mid, ql, qr, k);
	if (mid < qr) insert(rc[x], mid + 1, r, ql, qr, k);
}

void query(int x, int l, int r, int pos, int *arr, int &tot) {
	if (!x) return;
	for (int val : cargo[x]) arr[++ tot] = val;
	if (l == r) return;
	int mid = (l + r) >> 1;
	if (pos <= mid) query(lc[x], l, mid, pos, arr, tot);
	else query(rc[x], mid + 1, r, pos, arr, tot);
}

void solve(int x, int y, int t) {
	int len1 = 0, len2 = 0;
	query(rt[x], 1, m, t, s1, len1);
	query(rt[y], 1, m, t, s2, len2);

	int pos_x = lower_bound(suf[x].begin(), suf[x].end(), make_pair(t + 1, 0)) - suf[x].begin() - 1;
	for (int i = 0; i <= pos_x; i ++) s1[++ len1] = suf[x][i].second;
	int pos_y = lower_bound(suf[y].begin(), suf[y].end(), make_pair(t + 1, 0)) - suf[y].begin() - 1;
	for (int i = 0; i <= pos_y; i ++) s2[++ len2] = suf[y][i].second;


	sort(s1 + 1, s1 + 1 + len1);

	int ans = 1e9;
	for (int i = 1; i <= len2; i ++) {
		int pos = lower_bound(s1 + 1, s1 + 1 + len1, s2[i]) - s1;
		if (pos <= len1) ans = min(ans, s1[pos] - s2[i]);
		if (pos >= 2) ans = min(ans, s2[i] - s1[pos - 1]);
	}
	cout << ans << "\n";
	cout.flush();
}

bool edB;

int main() {
	cerr << "Memory: " << (&stB - &edB) / 1024.0 / 1024.0 << "MB\n"; 
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	cin >> n >> k >> m >> q;
	for (int i = 1; i <= n; i ++) cin >> a[i];
	for (int i = 1, x, y; i <= m; i ++) {
		cin >> x >> y; ++ x, ++ y;
		evt[x].emplace_back(y, i);
		evt[y].emplace_back(x, i);
	}
	for (int x = 1; x <= n; x ++) {
		// cerr << x << "\n";
		for (auto [y, t] : evt[x]) {
			if (v[y]) {
				insert(rt[x], 1, m, v[y], t - 1, a[y]);
				v[y] = 0;
			} else {
				v[y] = t;
			}
		}
		for (auto [y, t] : evt[x]) if (v[y]) suf[x].emplace_back(v[y], a[y]), v[y] = 0;
		sort(suf[x].begin(), suf[x].end());
	}
	debug("cnt: %d", cnt);
	while (q --) {
		int x, y, t; cin >> x >> y >> t;
		solve(x + 1, y + 1, t);
	}
	cerr << "Time: " << clock() / 1000.0 << "S\n";
	return 0;
}
```
