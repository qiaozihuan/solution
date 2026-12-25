很有意思的构造。

### 思路：

显然可以转化成黑白染色，颜色数相同都是 $\frac{n}{2}$ 且不存在 $=k$ 的同色简单路径；最后输出的时候交替输出即可。

对于 $k = 1$ 显然无解。

对于 $k = 2$，显然因为先后手选了一个点后，另外一个点必须要选它所有的邻居，所以可以看作一个选深度为奇数的，一个选深度为偶数的，两个大小不同则无解。

对于 $k \ge 4$，这个做法比较多，注意到任意 $\ge 4$ 的路径含有的点按深度模 $3$ 一定会出现 $\{0, 1, 2\}$；于是想到将所有点按照深度模 $3$ 分类 $R_0, R_1, R_2$，按照大小排序后 $R'_0, R'_1 \le \frac{n}{2}$，于是先后手可以分别选一个，然后 $R'_2$ 任意分给它们即可，此时任何同色路径不会同时包含模 $3$ 下的 $\{0, 1, 2\}$，所以合法。

对于 $k = 3$，想不到好一点的构造方法，注意到 $n \le 10^k = 1000$，于是可以暴力 dp，具体的，考虑 $dp_{u, i, 0/1, 0/1}$ 表示树上 $u$ 子树内有 $i$ 个黑点，当且点 $u$ 是否是黑，以及它儿子中是否有同色点和它相邻。

转移直接树上背包是容易的，具体的，考虑合并两个子树 $u, v$，枚举 $x_0, x_1, y_0, y_1$，有：

$$f_{new, i + j, x_0, x_1 + [x_0 = y_0]} \gets f_{u, i, x_0, x_1} f_{v, j, y_0, y_1}$$

因为不能出现 $=3$ 的路径，所以上述转移要满足 $x_0 = y_0$ 时 $x_1 = y_1 = 0$。

构造方案直接记录下转移的前驱是什么即可；时间复杂度为 $O(n^2)$（$k = 3$） 或者 $O(n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e6 + 10, M = 1e3 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, k;
int dep[N], p[3];
vector<int> E[N];
vector<int> V[2], R[3];
inline bool cmp(int x, int y){
    return R[x].size() < R[y].size();
}
inline void add(int u, int v){
    E[u].push_back(v);
    E[v].push_back(u);
}
inline void dfs(int u, int fa){
    for(auto v : E[u]){
        if(v == fa)
          continue;
        dep[v] = dep[u] + 1;
        dfs(v, u);
    }
}
inline void print(){
    puts("Cerydra~");
    for(int i = 0; i < (n >> 1); ++i){
        write(V[0][i]);
        putchar(' ');
        write(V[1][i]);
        putchar(' ');
    }
    putchar('\n');
}
int siz[M];
pair<int, int> pre[M][M >> 1][2][2];
bool dp[M][M >> 1][2][2], f[M][M >> 1][2][2];
inline void solve(int u, int fa){
    dp[u][0][0][0] = dp[u][1][1][0] = 1;
    siz[u] = 1;
    for(auto v : E[u]){
        if(v == fa)
          continue;
        solve(v, u);
        for(int i = 0; i <= siz[u]; ++i){
            for(int j = 0; j <= siz[v] && i + j <= (n >> 1); ++j){
                for(int x0 = 0; x0 <= 1; ++x0){
                    for(int x1 = 0; x1 <= 1; ++x1){
                        if(!dp[u][i][x0][x1])
                          continue;
                        for(int y0 = 0; y0 <= 1; ++y0){
                            for(int y1 = 0; y1 <= 1; ++y1){
                                if(x0 == y0 && (x1 || y1))
                                  continue;
                                if(!dp[v][j][y0][y1])
                                  continue;
                                f[v][i + j][x0][x1 + (x0 == y0)] = 1;
                                pre[v][i + j][x0][x1 + (x0 == y0)] = {i, x1};
                            }
                        }
                    }
                }
            }
        }
        siz[u] += siz[v];
        siz[u] = min(siz[u], n >> 1);
        for(int i = 0; i <= siz[u]; ++i)
          dp[u][i][0][0] = f[v][i][0][0], dp[u][i][0][1] = f[v][i][0][1], dp[u][i][1][0] = f[v][i][1][0], dp[u][i][1][1] = f[v][i][1][1];
    }
}
inline void work(int u, int fa, int num, int op1, int op2){
    V[op1].push_back(u);
    // cerr << "now: " << u << ' '<< num << ' ' << op1 << ' ' << op2 << '\n';
    reverse(E[u].begin(), E[u].end());
    for(auto v : E[u]){
        if(v == fa)
          continue;
        int x1 = pre[v][num][op1][op2].se;
        int scnt = num - pre[v][num][op1][op2].fi;
        // cerr << v << ' ' << scnt << ' ' << pre[v][num][op] << ' ' << f[v][num][op] << '\n';
        num = pre[v][num][op1][op2].fi;
        bool flag = 1;
        int x0 = op1;
        for(int y0 = 0; y0 <= 1 && flag; ++y0){
            for(int y1 = 0; y1 <= 1 && flag; ++y1){
                if(x0 == y0 && (x1 || y1))
                  continue;
                if(!dp[v][scnt][y0][y1])
                  continue; 
                if(x1 + (x0 == y0) == op2){
                    work(v, u, scnt, y0, y1);
                    flag = 0;
                }
            }
        }
        op1 = x0, op2 = x1;
        assert(flag == 0);
    }
}
int main(){
    n = read(), k = read();
    for(int u, v, i = 1; i < n; ++i){
        u = read(), v = read();
        add(u, v);
    }
    if(k == 1){
        puts("Neil_Qian AKIOI");
        return 0;
    }
    dfs(1, 1);
    if(k == 2){
        for(int i = 1; i <= n; ++i)
          V[dep[i] & 1].push_back(i);
        if(V[0].size() != V[1].size()){
            puts("Neil_Qian AKIOI");
            return 0;
        }
        print();
        return 0;
    }
    if(k >= 4){
        p[0] = 0, p[1] = 1, p[2] = 2;
        for(int i = 1; i <= n; ++i)
          R[dep[i] % 3].push_back(i);
        sort(p, p + 3, cmp);
        V[0] = R[p[0]], V[1] = R[p[1]];
        for(auto v : R[p[2]]){
            if(V[0].size() < V[1].size())
              V[0].push_back(v);
            else
              V[1].push_back(v);
        }
        print();
        return 0;
    }
    solve(1, 1);
    bool flag = dp[1][(n >> 1)][0][0] | dp[1][(n >> 1)][0][1] | dp[1][(n >> 1)][1][0] | dp[1][(n >> 1)][1][1];
    if(!flag){
        puts("Neil_Qian AKIOI");
        return 0;
    }
    for(int i = 0; i < 4; ++i){
        if(dp[1][n >> 1][i & 1][i >> 1]){
            work(1, 1, n >> 1, i & 1, i >> 1);
            break;
        }
    }
    print();
	return 0;
}
```
