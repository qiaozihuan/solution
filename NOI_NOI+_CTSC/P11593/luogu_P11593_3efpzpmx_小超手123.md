### 分析：

好题。

时光倒流，二分答案 $k$，问题变为：初始在边缘，你有 $k$ 个金币，地图上一开始没有金币，选择边缘当做起点，终点任意，要把这 $k$ 个金币放在格子上，每到一个格子 $(i,j)$，都需要满足 $k \le a_{i,j}$。原因显然。

将点权改成边权，边权 $\min(a_{x_{1},y_{1}},a_{x_{2},y_{2}})$，其中 $(x_{1},y_{1})$ 和 $(x_{2},y_{2})$ 相邻。限制变为想要去到相邻的点必须满足 $k \le w$，其中 $w$ 是边权。

在我们的贪心策略中，每次都尽量往边权大的走，猜测只走 kruskal 最大生成树的边就行了。证明考虑 kruskal 的算法过程，由于边权是从大到小加的。如果 $u \to v$ 存在一条**不完全**经过 kruskal 最大生成树的合法路径，替换掉非树边一定也合法。证明细节留给读者。

于是可以建出 kruskal 重构树，进行树形 dp。记 $f_{u}$ 表示起点在 $u$ 子树内，最少剩下的金币数。转移很简单：

- 起点在左子树：如果 $f_{ls} \le w_{u}$，那么 $f_{ls} - (siz_{u}-siz_{ls}) \to f_{u}$。其中 $siz_{u}$ 表示 $u$ 子树内的叶子个数。
- 起点在右子树：如果 $f_{rs} \le w_{u}$，那么 $f_{rs}-(siz_{u}-siz_{rs}) \to f_{u}$。

- 起点在 $u$：如果 $u$ 是边缘点且 $k \le a_{u}$，那么 $k-1 \to f_{u}$。$u$ 肯定是 kruskal 的边缘点。

如果 $f_{rt} \le 0$，说明 $k$ 合法。时间复杂度 $O(nm \log nm)$。

### 代码：

```cpp
#include<bits/stdc++.h>
#define N 4000006
#define il inline
using namespace std;

#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf[1 << 23], *p1 = buf, *p2 = buf, ubuf[1 << 23], *u = ubuf;

int read() {
    int p = 0, flg = 1;
    char c = getchar();
    while (c < '0' || c > '9') {
        if (c == '-') flg = -1;
        c = getchar();
    }
    while (c >= '0' && c <= '9') {
        p = p * 10 + c - '0';
        c = getchar();
    }
    return p * flg;
}

void print(int x) {
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) print(x / 10);
	putchar('0' + x % 10);
}

int n, m, tot, len;
vector<int>a[N];
int walk[3][3] = {{1, 0}, {0, 1}};

struct edge {
    int i1, j1, i2, j2, w;
}e[N];
bool cmp(edge A, edge B) {
    return A.w > B.w;
}

int fa[N], w[N], ls[N], rs[N], f[N], siz[N];
il int find(int x) {
    return fa[x] == x ? x : (fa[x] = find(fa[x])); 
}
il int Get(int x, int y) {
    return (x - 1) * m + y; //bug2
}

vector<int>now;
void Go(int x) {
	if(x <= n * m) return;
	Go(ls[x]); Go(rs[x]);
    now.push_back(x);
}

bool check(int k) {
    for(int i = 1; i <= n; i++)
    for(int j = 1; j <= m; j++) 
        f[Get(i, j)] = ((i == 1 || i == n || j == 1 || j == m) && (k <= a[i][j]) ? k - 1 : 1e9);  //bug1
    for(auto x : now) {
    	siz[x] = siz[ls[x]] + siz[rs[x]];
    	f[x] = 1e9;
    	if(f[ls[x]] <= w[x]) f[x] = min(f[x], f[ls[x]] - (siz[x] - siz[ls[x]]));
    	if(f[rs[x]] <= w[x]) f[x] = min(f[x], f[rs[x]] - (siz[x] - siz[rs[x]]));
	}
    return f[len] <= 0;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    n = read(), m = read();
    for(int i = 1; i <= n; i++) {
        a[i].push_back(0);
        for(int j = 1, x; j <= m; j++) {
            x = read();
            a[i].push_back(x);
        }
    }

    tot = 0; //bug4
    len = n * m;
    for(int i = 1; i <= n; i++)
    for(int j = 1; j <= m; j++) {
        for(int s = 0; s < 2; s++) {
            int nx = i + walk[s][0], ny = j + walk[s][1];
            if(nx < 1 || ny < 1 || nx > n || ny > m) continue;
            e[++tot] = ((edge){i, j, nx, ny, min(a[i][j], a[nx][ny])});
        }
        siz[Get(i, j)] = 1;
    }
    sort(e + 1, e + tot + 1, cmp);
    for(int i = 1; i <= n * m + tot; i++) fa[i] = i;
    for(int i = 1; i <= tot; i++) {
        int f1 = find(Get(e[i].i1, e[i].j1)), f2 = find(Get(e[i].i2, e[i].j2));
        if(f1 == f2) continue;
        //printf("add : (%lld, %lld) -> (%lld, %lld)\n", e[i].i1, e[i].j1, e[i].i2, e[i].j2);
        w[++len] = e[i].w;
        ls[len] = f1, rs[len] = f2; //bug4
        fa[f1] = fa[f2] = len; //bug3
    }
	Go(len);
    //cout << check(4) << endl;
    int L = 1, R = n * m, mid, ans = 0;
    while(L <= R) {
        mid = (L + R) / 2;
        if(check(mid)) {
            ans = mid;
            L = mid + 1;
        }
        else R = mid - 1;
    }
    print(ans);
    return 0;
}

/*
2 2
1 2
3 3
*/
```
