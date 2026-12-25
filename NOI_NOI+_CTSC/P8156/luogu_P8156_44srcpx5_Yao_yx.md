### [P8156 「PMOI-5」奇怪的方程](https://www.luogu.com.cn/problem/P8156)

将没有确定的位置称为空位。首先 $\sum a\neq\sum b$ 则无解，如果某一行或每一列都确定了但是其总和与要求的不同则也是无解。然后如果某一行或某一列只剩一个位置没有确定，则可以确定这个位置。可以用一个队列将所有这些可以确定的位置确定了。这样每一行每一列要么没有空位要么有 $\ge 2$ 个空位。

如果 $m=0$，则可以将 $a_{2\sim n,2\sim n}$ 都钦定是 $0$，容易发现剩下的位置可以唯一确定。先将这个没有任何限制的 $m=0$ 的矩阵 $b_{i,j}$ 拿出来，然后通过调整使得满足这 $m$ 个条件。

现在需要在调整过程中逐渐满足一些位置的限制，并且不能改变每行每列的总和。先构造出一种基础的调整操作：对于 $p<q,s<t$ 以及一个数 $x$，可以执行如下操作：将 $b_{p,s}$ 和 $b_{q,t}$ 都加 $x$，并且将 $b_{p,t}$ 和 $b_{q,s}$ 都减 $x$。容易发现这样只会改变一些位置的数而不会改变行列的总和。

更进一步地，可以选出 $2k$ 个位置 $(x_1,y_1),(x_2,y_2),\cdots,(x_{2k},y_{2k})$，满足对任意奇数 $i$ 都有 $x_i=x_{i+1}$；对任意偶数 $i$ 都有 $y_i=y_{i+1}$（也包括 $y_{2k}=y_1$）。然后选出一个数 $x$，并执行一下操作：对任意奇数 $i$，让 $b_{x_i,y_i}$ 加 $x$；对任意偶数 $i$，让 $b_{x_i,y_i}$ 减 $x$。发现这样也是不会改变行列总和的。

显然可以让这个操作的这些位置互不相同。而且还可以让每一行或每一列在这些位置中只出现 $\le 2$ 次。因为如果 $>2$ 次的话可以直接将中间的位置跳过不管，只跳第一次和最后一次的位置。可以发现如果有了这两个限制，这个路径长度就是 $O(n)$ 的。

注意到若有解则可以只通过这个操作变成最终状态，而且若无解通过这个操作也不能变成最终状态。这是因为由于每时每刻都是满足了行列总和的限制，那么如果要对一个位置进行调整，则需要将对应的行上的一个点和列上的一个点进行反过来地调整，这样就构成了上述操作。所以后面的调整都可以只执行这个操作。

这个操作实际上就是从一个点出发往一边走到一个点，然后方向旋转 $90^\circ$，然后再走到一个点，再旋转 $90^\circ$，一直这样操作下去，最后回到原点。容易发现这样一定走了偶数个点。

先满足 $a_{2\sim n,2\sim n}$ 的限制。对于一个有限制的位置 $(x,y)$，现在要让当前的值 $b_{x,y}$ 变成希望变成的值 $a_{x,y}$，可以执行一下操作：令 $w=a_{x,y}-b_{x,y}$，让 $b_{x,y}$ 和 $b_{1,1}$ 加 $w$，并且让 $b_{x,1}$ 和 $b_{1,y}$ 减 $w$。这样就能在不管 $b_{1,*}$ 和 $b_{*,1}$ 是多少的前提下满足 $a_{2\sim n,2\sim n}$ 的限制了。

然后考虑满足 $a_{2\sim n,1}$ 的限制。对于一个有限制位置 $a_{x,1}$（$x\ge 2$），如果 $a_{x,2\sim n}$ 都不是空位，则此时 $a_{x,1}$ 一定等于 $b_{x,1}$，因为一行总和是固定不变的，而其他位置都满足了所以这个位置一定也是满足的。否则至少存在一个位置是空位，任选一个这样的空位 $(x,y)$。执行一下操作：令 $w=a_{x,1}-b_{x,1}$，让 $b_{x,1}$ 和 $b_{1,y}$ 都加 $w$，并且让 $b_{x,y}$ 和 $b_{1,1}$ 都减 $w$。这样就能在保持 $a_{2\sim n,2\sim n}$ 的限制且不管 $b_{1,*}$ 是多少的前提下满足 $a_{2\sim n,1}$ 的限制了。

最后考虑满足 $a_{1,*}$ 的限制。此时 $a_{2\sim n,1\sim n}$ 的限制都已经被满足。那么对于每一行 $t$，如果 $(t,x)$ 和 $(t,y)$ 都是空位则在这两个位置之间连一条边。对于每一列 $t$，如果 $(x,t)$ 和 $(y,t)$ 都是空位则也在这两个位置直接连一条边。上述连边均在 $(2\sim n,1\sim n)$ 中连。那么 $(2\sim n,1\sim n)$ 的所有空位就会形成若干个连通块。若一个连通块包含了 $(*,y)$，则这个连通块会包含第 $y$ 列的所有空位。那么每个连通块实际上就是由若干列的所有空位组成的，且每个连通块之间互不影响，于是把每个连通块拿出来单独考虑。

对于一个连通块，假设其包含了第 $y_1,y_2,\cdots,y_k$ 列。现在希望通过上述那个较为复杂的操作满足 $(1,y_1),(1,y_2),\cdots,(1,y_k)$ 中有限制的位置。假设现在要满足 $(1,y_i)$ 的限制，那上述路径一定会经过一个 $(1,y_j)$，因为如果走到其他连通块的 $(1,*)$ 就走不回来了。但是如果 $(1,y_j)$ 也是有限制的就会对 $(1,y_j)$ 有影响，故考虑以下操作：

若 $(1,y_1),(1,y_2),\cdots,(1,y_k)$ 中存在空位，则令 $(1,y_j)$ 为这个空位。对于每个有限制的 $(1,y_i)$，找一条 $(1,y_i)$ 到 $(1,y_j)$ 的路径，并令 $w=a_{1,y_i}-b_{1,y_i}$，执行上述操作。那么由于一行只会出现至多 $2$ 次，这样只会影响 $(1,y_j)$ 这个空位，显然是可行的。

若 $(1,y_1),(1,y_2),\cdots,(1,y_k)$ 中不存在空位，则每个 $(1,y_i)$ 都希望加上 $w_i=a_{1,y_i}-b_{1,y_i}$。由于每次操作都会使其中一个 $w_*$ 加上某个数，其中一个 $w_*$ 减去这个数，所以 $\sum\limits_{i=1}^kw_i$ 的总和是不变的。而最后目标状态是 $\sum\limits_{i=1}^kw_i=0$，所以 $\sum\limits_{i=1}^kw_i=0$ 是一个必要条件。不过这个条件同时也是充分条件，因为可以执行以下操作：对于每个 $2\le i\le k$，找到一条从 $(1,y_i)$ 到 $(1,y_1)$ 再回来的路径，然后令 $w=w_i$ 并执行上述操作。那么 $2\le i\le k$ 的 $(1,y_i)$ 都满足条件了。而 $(1,y_1)$ 这个位置被减了 $\sum\limits_{i=2}^kw_i$，而 $w_1=-\sum\limits_{i=2}^kw_i$，所以 $(1,y_1)$ 也满足了限制。

对每个连通块分别这样考虑即可。现在问题是需要找到一条从给定的起点 $(1,x)$ 到给定的终点 $(1,y)$ 的路径。观察上述两个分类讨论，发现终点 $(1,y)$ 都是固定的。所以可以从终点 $(1,y)$ 开始 bfs。bfs 过程中记录 $(x,y,0/1)$ 表示当前走到 $(x,y)$ 且走到 $(x,y)$ 是按行的方向走的还是按列的方向走的。由于是 bfs，可以让每个 $(x,y,0/1)$ 的状态只被更新并访问一遍，所以这样是 $O(n^2)$ 的。由于是连通块，所以一定能找到一条从起点到终点的路径，而如果往同一个方向走 $\ge 2$ 次则可以直接从第一个位置走到最后一个位置，所以任意一条路径会对应一条上述每次都旋转 $90^\circ$ 的路径。故这个路径总是存在的。至于为什么是 bfs 而不是 dfs，是因为要找的是最短路径，这样才能保证路径长度是 $O(n)$ 的。也就是每一条起点到终点的路径都是 $O(n)$ 的，而只有 $O(n)$ 条起点到终点的路径，故按上述方式更新路径的复杂度也是 $O(n^2)$ 的。

如果直接用并查集把所有点缩起来就是 $O(n^2\alpha(n)+m)$ 的。但是由于每一列的点都在同一个连通块内，故可以只对列用并查集缩起来。总时间复杂度 $O(n^2+m)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int MAXN = 2005;
int n, m; ll a[MAXN], b[MAXN], c[MAXN][MAXN], d[MAXN][MAXN];
int A[MAXN], B[MAXN], id[MAXN * MAXN], pre[2][MAXN][MAXN];
int fa[MAXN], siz[MAXN]; bool vis[MAXN];
int C[MAXN][MAXN], D[MAXN][MAXN], lc[MAXN], ld[MAXN];
vector<pair<int, int>> vec[MAXN];
int find(int x){ return x == fa[x] ? x : fa[x] = find(fa[x]); }
void merge(int x, int y){
    int p = find(x), q = find(y);
    if(p == q) return;
    if(siz[p] < siz[q]) swap(p, q);
    fa[q] = p, siz[p] += siz[q];
}
int get(int x, int y){ return (x - 1) * n + y; }

void solve(){
    cin >> n >> m;
    for(int i = 1; i <= n; ++i) cin >> a[i], A[i] = n;
    for(int i = 1; i <= n; ++i) cin >> b[i], B[i] = n, vis[i] = false;
    for(int i = 1; i <= n; ++i) for(int j = 1; j <= n; ++j) d[i][j] = -1e18;
    bool flag = true;
    for(int i = 1, p, q; i <= m; ++i){
        cin >> p >> q; int x = (p - 1) / n + 1, y = (p - 1) % n + 1;
        if(d[x][y] != -1e18){
            if(d[x][y] != q) flag = false;
            continue;
        }
        d[x][y] = q; A[x]--, B[y]--;
    }
    if(!flag) return cout << "No Solution\n", void();
    ll sa = accumulate(a + 1, a + n + 1, 0ll), sb = accumulate(b + 1, b + n + 1, 0ll);
    if(sa != sb) return cout << "No Solution\n", void();
    for(int i = 1; i <= n; ++i) if(!A[i]){
        ll res = 0; for(int j = 1; j <= n; ++j) res += d[i][j];
        if(res != a[i]) return cout << "No Solution\n", void();
    }
    for(int i = 1; i <= n; ++i) if(!B[i]){
        ll res = 0; for(int j = 1; j <= n; ++j) res += d[j][i];
        if(res != b[i]) return cout << "No Solution\n", void();
    }
    queue<pair<int, int>> q;
    for(int i = 1; i <= n; ++i) if(A[i] == 1) q.push({i, 0});
    for(int i = 1; i <= n; ++i) if(B[i] == 1) q.push({i, 1});
    while(!q.empty()){
    	auto [i, o] = q.front(); q.pop();
        if(!o){
            if(A[i] != 1) continue;
            ll res = 0; int Y = 0;
            for(int j = 1; j <= n; ++j) if(d[i][j] != -1e18) res += d[i][j];
            for(int j = 1; j <= n; ++j) if(d[i][j] == -1e18) d[i][j] = a[i] - res, Y = j;
            A[i]--, B[Y]--;
            if(B[Y] == 1) q.push({Y, 1});
        }else{
            if(B[i] != 1) continue;
            ll res = 0; int X = 0;
            for(int j = 1; j <= n; ++j) if(d[j][i] != -1e18) res += d[j][i];
            for(int j = 1; j <= n; ++j) if(d[j][i] == -1e18) d[j][i] = b[i] - res, X = j;
            B[i]--, A[X]--;
            if(A[X] == 1) q.push({X, 0});
        }
    }
    for(int i = 2; i <= n; ++i) for(int j = 2; j <= n; ++j) c[i][j] = 0;
    for(int i = 2; i <= n; ++i) c[1][i] = b[i];
    for(int i = 2; i <= n; ++i) c[i][1] = a[i];
    c[1][1] = a[1] - (sb - b[1]);
    for(int i = 2; i <= n; ++i) for(int j = 2; j <= n; ++j) if(d[i][j] != -1e18){
        c[i][j] += d[i][j], c[1][1] += d[i][j];
        c[1][j] -= d[i][j], c[i][1] -= d[i][j];
    }
    for(int i = 2; i <= n; ++i){
        if(d[i][1] == -1e18 || d[i][1] == c[i][1]) continue;
        int pos = 0;
        for(int j = 2; j <= n; ++j) if(d[i][j] == -1e18){
            pos = j; break;
        }
        ll X = d[i][1] - c[i][1];
        c[i][1] += X, c[1][pos] += X;
        c[i][pos] -= X, c[1][1] -= X;
    }
    for(int i = 1; i <= n; ++i) siz[fa[i] = i] = 1;
    for(int i = 2; i <= n; ++i){
        int pos = 0;
        for(int j = 1; j <= n; ++j) if(d[i][j] == -1e18){
            if(!pos) pos = j;
            else merge(pos, j);
        }
    }
    int tot = 0;
    for(int i = 1; i <= n; ++i) if(B[i]){
        if(i == find(i)) id[i] = ++tot;
    }
    for(int i = 1; i <= tot; ++i) vector<pair<int, int>>().swap(vec[i]);
    for(int i = 2; i <= n; ++i) for(int j = 1; j <= n; ++j) if(d[i][j] == -1e18){
        vec[id[find(j)]].push_back({i, j});
    }
    for(int i = 1; i <= n; ++i) for(int j = 1; j <= n; ++j) pre[0][i][j] = pre[1][i][j] = 0;
    for(int i = 1; i <= tot; ++i){
        for(int j = 2; j <= n; ++j) lc[j] = 0;
        for(int j = 1; j <= n; ++j) ld[j] = 0;
        for(auto [x, y] : vec[i]){
            C[x][++lc[x]] = y;
            D[y][++ld[y]] = x;
        }
        int pos = 0;
        for(int j = 1; j <= n; ++j) if(ld[j] && d[1][j] == -1e18){
            pos = j; break;
        }
        if(pos){
            queue<array<int, 3>> q;
            for(int i = 2; i <= n; ++i) if(d[i][pos] == -1e18) q.push({i, pos, 0}), pre[0][i][pos] = -1;
            ld[pos] = 0;
            while(!q.empty()){
            	auto [x, y, o] = q.front(); q.pop();
                if(o == 1 && !vis[y] && d[1][y] != -1e18){
                    ll now = d[1][y] - c[1][y]; vis[y] = true;
                    c[1][y] += now, now = -now;
                    int X = x, Y = y, oo = 1;
                    while(true){
                        c[X][Y] += now; now = -now;
                        if(oo == 1) Y = pre[1][X][Y];
                        else X = pre[0][X][Y];
                        oo ^= 1;
                        if(X == -1) break;
                    }
                    c[1][Y] += now;
                }
                if(!o){
                    for(int j = 1; j <= lc[x]; ++j) if(C[x][j] != y){
                        pre[1][x][C[x][j]] = y;
                        q.push({x, C[x][j], 1});
                    }
                    lc[x] = 0;
                    if(!pre[1][x][y]) C[x][++lc[x]] = y;
                }else{
                    for(int j = 1; j <= ld[y]; ++j) if(D[y][j] != x){
                        pre[0][D[y][j]][y] = x;
                        q.push({D[y][j], y, 0});
                    }
                    ld[y] = 0;
                    if(!pre[0][x][y]) D[y][++ld[y]] = x;
                }
            }
        }else{
            for(int j = 1; j <= n; ++j) if(ld[j]){ pos = j; break; }
            queue<array<int, 3>> q;
            for(int i = 2; i <= n; ++i) if(d[i][pos] == -1e18) q.push({i, pos, 0}), pre[0][i][pos] = -1;
            ld[pos] = 0;
            while(!q.empty()){
            	auto [x, y, o] = q.front(); q.pop();
                if(o == 1 && !vis[y] && y != pos && d[1][y] != -1e18){
                    ll now = d[1][y] - c[1][y]; vis[y] = true;
                    c[1][y] += now, now = -now;
                    int X = x, Y = y, oo = 1;
                    while(true){
                        c[X][Y] += now; now = -now;
                        if(oo == 1) Y = pre[1][X][Y];
                        else X = pre[0][X][Y];
                        oo ^= 1;
                        if(X == -1) break;
                    }
                    c[1][Y] += now;
                }
                if(!o){
                    for(int j = 1; j <= lc[x]; ++j) if(C[x][j] != y){
                        pre[1][x][C[x][j]] = y;
                        q.push({x, C[x][j], 1});
                    }
                    lc[x] = 0;
                    if(!pre[1][x][y]) C[x][++lc[x]] = y;
                }else{
                    for(int j = 1; j <= ld[y]; ++j) if(D[y][j] != x){
                        pre[0][D[y][j]][y] = x;
                        q.push({D[y][j], y, 0});
                    }
                    ld[y] = 0;
                    if(!pre[0][x][y]) D[y][++ld[y]] = x;
                }
            }
            if(d[1][pos] != c[1][pos]) return cout << "No Solution\n", void();
        }
    }
    for(int i = 1; i <= n; ++i) for(int j = 1; j <= n; ++j){
        if(d[i][j] != -1e18) if(c[i][j] != d[i][j]) return cout << "No Solution\n", void();
    }
    for(int i = 1; i <= n; ++i){
        ll res = 0; for(int j = 1; j <= n; ++j) res += c[i][j];
        if(a[i] != res) return cout << "No Solution\n", void();
    }
    for(int i = 1; i <= n; ++i){
        ll res = 0; for(int j = 1; j <= n; ++j) res += c[j][i];
        if(b[i] != res) return cout << "No Solution\n", void();
    }
    cout << "OK\n";
    for(int i = 1; i <= n; ++i) for(int j = 1; j <= n; ++j) cout << c[i][j] << ' '; cout << '\n';
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);

    int T; cin >> T; while(T--) solve();

    return 0;
}
```
