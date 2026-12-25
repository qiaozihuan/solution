*这是本题原先的官方题解。直到……*

考察的知识点（~~出题人让我加上来的~~）：
- 【5】广度优先搜索
- 【4】简单动态规划
- 【3】模运算与同余

# Algorithm

很明显，每个点只应该经过一次，因为经过一个点第二次相当于在第一次经过后停留一段时间。

由于 $t_i=2$ 的道路比较难处理，我们考虑对 $t_i=2$ 的道路进行讨论：设 $f_{i,j}$ 为当前在 $i$ 号点，下一次经过的 $t_i=2$ 的道路（也可以不经过，此时 $j=0$）所对应的指令的编号为 $j$ 时，可能的最早时刻（包括天数和当天已经走过的道路条数），那么答案就是 $f_{i,0}$。

由于每个点只应该经过一次，我们可以使用 BFS 进行状态转移：

- 若 $j=0$，选择一条 $t_x=1$ 的道路进行转移。
- 若 $j\ne 0$，可以选择一条 $t_x=1$ 的道路进行转移，也可以对应向指令编号为 $j$ 的（$t_x=2$ 的）道路进行转移。

由于每个点只应该经过一次，每个状态（一共 $O(nm)$ 个）对每条道路（一共 $n$ 条）更新一次即可。

**此外，每个状态每天都要扔进 BFS 队列一次，因为每个状态对每条（对它来说合法的）道路都要进行一次转移。**

最终的时间复杂度为 $O(nm) \times n = O(n^2m)$，空间复杂度为 $O(nm)$。

# Code #1

**这份代码是验题人（我）的 AC 代码，思路和上面的分析一致，但不是出题人的 std。**

```cpp
#include <bits/stdc++.h>
using namespace std;
queue<pair<int, char> > q;
const int M = 100000 + 12;
const int N = 20 + 2;
const pair<char, int> I = make_pair((char) 0x7f, 0x7f7f7f7f);
pair<char, int> s[M][N];
bool alr[M][N];
int c[N], t[N], x[N], d[N], ns[N], fs[N];
int main()
{
    memset(s, 0x7f, sizeof s);
    int n, m;
    cin >> n >> m;
    for (int i = 1; i <= n; i++)
    {
        cin >> c[i];
        c[i] = min(c[i], 100000);
    }
    for (int i = 1; i <= n; i++)
        cin >> t[i] >> x[i] >> d[i];
    for (int i = 1; i <= n; i++)
    {
        ns[i] = fs[d[i]];
        fs[d[i]] = i;
    }
    d[0] = 0x7f;
    pair<char, int> moment, next;
    moment = make_pair(1, 0);
    q.push(make_pair(0, 0));
    alr[0][0] = true;
    s[0][0] = make_pair(1, 0);
    for (int i = 1; i <= n; i++)
        if (t[i] == 2)
        {
            s[0][i] = make_pair(1, 0);
            q.push(make_pair(0, i));
            alr[0][i] = true;
        }
    while (1)
    {
        next = moment;
        next.second++;
        if (next.second == c[next.first])
        {
            next.first++;
            next.second = 0;
        }
        if (moment.first > n) break;
        if (moment.second == 0)
        {
            for (int i = 0; i <= m; i++)
                for (int j = 0; j <= n; j++)
                    if (s[i][j] != I && d[j] >= moment.first) q.push(make_pair(i, j));
        }
        int count = q.size();
        while (count--)
        {
            pair<int, char> u = q.front();
            q.pop();
            if (u.second == 0)
            {
                int i = fs[moment.first];
                while (i)
                {
                    if (t[i] == 2)
                    {
                        i = ns[i];
                        continue;
                    }
                    if (u.first + x[i] > m)
                    {
                        i = ns[i];
                        continue;
                    }
                    if (alr[u.first + x[i]][0])
                    {
                        i = ns[i];
                        continue;
                    }
                    alr[u.first + x[i]][0] = true;
                    s[u.first + x[i]][0] = next;
                    q.push(make_pair(u.first + x[i], 0));
                    i = ns[i];
                }
            }
            else
            {
                int f = 2 * u.first;
                if (f >= x[u.second]) f -= x[u.second];
                if (moment.first == d[u.second])
                {
                    if (!alr[f][0])
                    {
                        alr[f][0] = true;
                        s[f][0] = next;
                        q.push(make_pair(f, 0));
                    }
                    for (int i = 1; i <= n; i++)
                    {
                        if (t[i] == 1) continue;
                        if (alr[f % x[i]][i]) continue;
                        alr[f % x[i]][i] = true;
                        s[f % x[i]][i] = next;
                        q.push(make_pair(f % x[i], i));
                    }
                }
                int i = fs[moment.first];
                while (i)
                {
                    if (t[i] == 2)
                    {
                        i = ns[i];
                        continue;
                    }
                    if (alr[(u.first + x[i]) % x[u.second]][u.second])
                    {
                        i = ns[i];
                        continue;
                    }
                    alr[(u.first + x[i]) % x[u.second]][u.second] = true;
                    s[(u.first + x[i]) % x[u.second]][u.second] = next;
                    q.push(make_pair((u.first + x[i]) % x[u.second], u.second));
                    i = ns[i];
                }
            }
        }
        moment = next;
    }
    for (int i = 1; i <= m; i++)
    {
        if (s[i][0] == I) cout << -1 << endl;
        else if (s[i][0].second == 0) cout << (int) s[i][0].first - 1 << endl;
        else cout << (int) s[i][0].first << endl;
    }
    return 0;
}
```

# Code #2

**这份代码是出题人的 std，但思路和上面的分析不完全一致。**

```cpp
#include <bits/stdc++.h>
#define REP(i, l, r) for (int i = (l); i <= (r); ++ i)
#define DEP(i, r, l) for (int i = (r); i >= (l); -- i)
#define fi first
#define se second
#define pb emplace_back
#define mems(x, v) memset((x), (v), sizeof(x))
using namespace std;
namespace Milkcat {
	typedef long long LL;
	typedef pair<LL, LL> pii;
	const int N = 1e5 + 5, M = 25;
	LL n, m, ct, x, y, z, c[N], pr[N], f[M][N], g[M][N], rs[N];
	vector<pii> s[N];
	int main() {
		cin >> n >> m;
		REP(i, 1, n) cin >> c[i];
		REP(i, 1, n) {
			cin >> x >> y >> z, s[z].pb(x, y);
			if (x == 2) pr[++ ct] = y, f[ct][0] = 1;
		}
		mems(rs, -1), f[0][0] = 1;
		REP(t, 1, n) {
			deque<pii> q;
			REP(i, 0, n) REP(j, 0, m) {
				g[i][j] = (f[i][j] ? 0 : 1e9);
				if (f[i][j]) q.emplace_back(i, j);
			}
			while (q.size()) {
				auto [u, v] = q.front(); q.pop_front();
				if (!u) {
					REP(i, 1, ct) {
						if (g[i][v] <= g[u][v]) continue;
						g[i][v] = g[u][v], q.emplace_front(i, v);
					}
				}
				for (auto [p, w] : s[t]) {
					int x = -1, y = -1;
					if (p == 1) {
						x = u, y = (u ? (v + w) % pr[u] : v + w);
						if (!u && y > m) continue;
					} else {
						if (w != pr[u]) continue;
						x = 0, y = v * 2 % w;
					}
					if (g[x][y] > g[u][v] + 1)
						g[x][y] = g[u][v] + 1, q.emplace_back(x, y);
				}
			}
			REP(i, 0, n) REP(j, 0, m)
				f[i][j] = (g[i][j] <= c[t] ? 1 : 0);
			REP(i, 1, m)
				if (f[0][i] && rs[i] < 0) rs[i] = t;
		}
		REP(i, 1, m) cout << rs[i] << '\n';
		return 0;
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T = 1;
	while (T --) Milkcat::main();
	return 0;
}
```
