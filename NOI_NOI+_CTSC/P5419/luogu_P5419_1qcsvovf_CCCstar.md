题意：请你给一个 $n$ 个点的无向完全图的每条边设置一个边权，要求所有边权互异并使得该图中最长的单调上升路径最短。保证 $n$ 是偶数。

  首先可以通过类似题面中的证明来证完全图的最长单调上升路径至少为 $n - 1$。证明：每个节点上有一个人。逐步设置边权为从 $1$ 到 $\frac{n(n-1)}{2}$，每设置一条边权，该边两个邻点上的人互换位置即各前进一步。这样每个人走的一定是单调上升路径。所有人总共走了 $2 \frac{n(n-1)}{2} = n(n-1)$ 步，根据鸽笼原理有一个人走的路径长至少为 $n - 1$。 

  构造方案为取出 $n - 1$ 个大小为 $\frac{n}{2}$ 的匹配，要求这些匹配间无重复边。对第 $i$ 组，将该组中 $\frac{n}{2}$ 条边的边权设为 $(i-1)\frac{n}{2} + 1$ 到 $i\frac{n}{2}$。这样每一条单调上升路径只能取一组中的一条边，所以最长单调上升路径的长为 $n-1$。

  问题变为对完全图构造 $n-1$ 个大小为 $\frac{n}{2}$ 的匹配的经典问题。构造一个 $n$ 阶对称拉丁方。且对角线上的数全部为 $n$。若 $(i,j)$ 上的数为 $x$，则让边 $i \to j$ 存在于第 $x$ 个匹配中。

  如何构造满足要求的对称拉丁方？首先构造一个 $n-1$ 阶对称拉丁方 $a$，满足 $a_{i,i}$ 的取值为 $1$ 到 $n - 1$。$a$ 的构造方法为 $a_{i,j} \gets (i + j) \bmod n - 1$。 用 $a$ 来构造满足要求的 $n$ 阶对称拉丁方 $b$。首先 $b_{i,i} = n$，其次若 $i \not= j$ 则 $b_{i,j} \gets a_{i,j}$。最后 $b_{n,i} = b_{i,n} \gets a_{i,i}$。复杂度 $O(n^2)$。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
typedef unordered_map < int, int > umpii;
typedef unordered_map < ll, ll > umpll;
typedef pair < int, int > pii;
typedef pair < ll, ll > pll;
typedef priority_queue < int, vector< int >, greater< int > > pqi;
typedef priority_queue < ll, vector< ll >, greater< ll > > pql;
#define mpr make_pair
#define FT first
#define SD second
#define isd isdigit
#define pb push_back
#define gcd __gcd
#define vc vector
#define lowbit(p) (p & (-p))
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define unmp unordered_map
const int inf = 0x3f3f3f3f;
const double eps = 1e-6;
const int N = 5e2 + 5;
int a[N][N], b[N][N], mp[N][N], n;
vc < pii > g[N];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    n--;
    for (int i = 1; i <= n; i++) 
        for (int j = 1; j <= n; j++)
            a[i][j] = ((i + j) % n == 0 ? n : (i + j) % n);
    n++;
    for (int i = 1; i <= n - 1; i++)
        for (int j = 1; j <= n - 1; j++)
            if (i != j)
                b[i][j] = a[i][j];
    for (int i = 1; i <= n; i++)
        b[i][i] = n;
    for (int i = 1; i <= n - 1; i++)
        b[i][n] = b[n][i] = a[i][i];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j < i; j++)
            g[b[i][j]].pb(mpr(i, j));
    for (int i = 1; i <= n - 1; i++) {
        for (int j = 0, u, v; j < (int)g[i].size(); j++) {
            u = g[i][j].FT, v = g[i][j].SD;
            mp[u][v] = mp[v][u] = (i - 1) * (n / 2) + j + 1;
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++)
            cout << mp[i][j] << ' ';
        cout << endl;
    }
    return 0;
}
```
