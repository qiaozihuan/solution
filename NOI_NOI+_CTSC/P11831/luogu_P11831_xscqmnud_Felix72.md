### 性质 AC

此时问题与 $a$ 无关，可以对操作分块，对于某一块操作，把与该块中修改操作无关的点拿出来进行一次全局 DP，这样每个询问要么是全局 DP 的结果，要么是该块内修改过的点（$O(B)$ 个）。

DP 的次数是 $O(\frac{n}{B})$ 次，总复杂度为 $O(\frac{n^2}{B} + nB)$。

### 性质 AB

此时问题是静态的，可以对 $a$ 的值域分块，每一块跑一个全局 DP，这样每个询问的查询复杂度是 $O(B)$。总复杂度为 $O(\frac{n^2}{B} + nB)$。

### 正解

正解是以上两个做法拼起来。既要对操作分块（设块长 $B_1$），每一块操作中也要对值域分块（设块长 $B_2$），其余做法不变。

分析块长：

- 全局 DP 的复杂度：每一块操作要进行一次 DP，每次 DP 需要分值域进行若干轮，复杂度为 $O(\frac{n^3}{B_1B_2})$；
- 询问的复杂度：询问的答案可能在全局 DP 里，也有可能在该块修改过的节点里，一次询问的复杂度为 $O(\frac{n}{B_2} + B_2 + B_1)$。

$B_1 = B_2 = n^{\frac{2}{3}}$ 时，复杂度较优。因为还需要 $O(1)$ 判断两点可达性，因此使用 bitset。设图和询问规模同阶，总复杂度为 $O(n^{\frac{5}{3}} + \frac{n^2}{\omega})$。

```cpp
/* COA-V Call of the Neon Colors */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

bool ST;

const int N = 100010, B_opt = 2500, B_v = 2500;
int Type, T, n, m, opn, a[N], b[N], rec_a[N]; vector < int > tr[N];
struct Opt {int opt, x, y, l, r;} op[N];

int f[N / B_v + 5][N]; bitset < N > mp[N]; int chk[N], chn;
int v_head[N], v_tail[N], v_id[N]; bool ban[N];
int op_head[N], op_tail[N], op_id[N];
inline void rebuild()
{
	for(int i = 1; i <= n; ++i) v_id[i] = (i - 1) / B_v + 1;
	for(int i = 1; i <= n; ++i) v_tail[v_id[i]] = i;
	for(int i = n; i >= 1; --i) v_head[v_id[i]] = i;
	for(int vid = 1; vid <= v_id[n]; ++vid)
	{
		for(int i = n; i >= 1; --i)
		{
			f[vid][i] = ((v_head[vid] <= a[i] && a[i] <= v_tail[vid] && !ban[i]) ? b[i] : 0);
			for(int j : tr[i]) f[vid][i] = max(f[vid][i], f[vid][j]);
		}
	}
}

inline void sol()
{
	for(int i = 1; i <= n; ++i) tr[i].clear();
	for(int i = 1; i <= n; ++i) mp[i].reset();
	
	cin >> n >> m >> opn;
	for(int i = 1, x, y; i <= m; ++i)
	{
		cin >> x >> y;
		tr[x].push_back(y);
	}
	for(int i = n; i >= 1; --i)
	{
		mp[i][i] = 1;
		for(int j : tr[i]) mp[i] |= mp[j];
	}
	
	for(int i = 1; i <= n; ++i) cin >> a[i], rec_a[a[i]] = i;
	for(int i = 1; i <= n; ++i) cin >> b[i];
	
	for(int i = 1; i <= opn; ++i)
	{
		cin >> op[i].opt;
		if(op[i].opt <= 2) cin >> op[i].x >> op[i].y;
		else cin >> op[i].x >> op[i].l >> op[i].r;
	}
	
	for(int i = 1, sum = 0; i <= opn; ++i)
	{
		op_id[i] = op_id[i - 1];
		if(i == 1 || sum > B_opt) ++op_id[i], sum = 0;
		if(op[i].opt <= 2) ++sum;
	}
	for(int i = 1; i <= opn; ++i) op_tail[op_id[i]] = i;
	for(int i = opn; i >= 1; --i) op_head[op_id[i]] = i;
	for(int opid = 1; opid <= op_id[opn]; ++opid)
	{
		for(int i = op_head[opid]; i <= op_tail[opid]; ++i)
			if(op[i].opt <= 2)
				ban[op[i].x] = ban[op[i].y] = true, chk[++chn] = op[i].x, chk[++chn] = op[i].y;
		sort(chk + 1, chk + chn + 1);
		chn = unique(chk + 1, chk + chn + 1) - chk - 1;
		rebuild();
		for(int i = op_head[opid]; i <= op_tail[opid]; ++i)
		{
			if(op[i].opt == 1) swap(a[op[i].x], a[op[i].y]), rec_a[a[op[i].x]] = op[i].x, rec_a[a[op[i].y]] = op[i].y;
			else if(op[i].opt == 2) swap(b[op[i].x], b[op[i].y]);
			else
			{
				int res = 0;
				for(int j = v_id[op[i].l] + 1; j < v_id[op[i].r]; ++j)
					res = max(res, f[j][op[i].x]);
				for(int j = op[i].l; j <= op[i].r && v_id[op[i].l] == v_id[j]; ++j)
					if(mp[op[i].x][rec_a[j]])
						res = max(res, b[rec_a[j]]);
				for(int j = op[i].r; j >= op[i].l && v_id[op[i].r] == v_id[j]; --j)
					if(mp[op[i].x][rec_a[j]])
						res = max(res, b[rec_a[j]]);
				for(int j = 1; j <= chn; ++j) if(mp[op[i].x][chk[j]] && op[i].l <= a[chk[j]] && a[chk[j]] <= op[i].r) res = max(res, b[chk[j]]);
				cout << res << '\n';
			}
		}
		memset(ban, 0, sizeof(ban)); chn = 0;
	}
}

bool ED;

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	cerr << "Memory : " << (&ST - &ED) / 1024.0 / 1024.0 << '\n';
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> Type >> T;
	while(T--) sol();
	return 0;
}
/*

*/
```
