> 现有 $n$ 个物品 $(x_i,w_i,h_i)$，表示第 $i$ 个物品在坐标 $x_i$ 处，价值系数为 $w_i$，高度为 $h_i$，$w_i$ 可以为负。再给出 $m$ 条限制 $(x_i,h_i)$。
>
> 记数组 $f_x$ 为坐标 $x$ 处的最低高度，初始全为 $0$，第 $i$ 条限制的作用是将 $f_x$ 对 $h_i-|x-x_i|$ 取 $\max$。你的得分定义为 $\sum \limits_{i=1}^n \min(f_{x_i}, h_i) \times w_i$。
>
> 现在你可以去除任意条限制，最大化得分并输出。
>
> $n \le 4 \times 10^3$，$m \le 2 \times 10^3$，$x \le 10^6$，$h_i \le 10^4$，1 秒，1024 MB。

考虑刻画第 $i$ 个限制的作用。可以发现，限制 $(x_i,h_i)$ 的作用是从该点出发引出两条直线，并用直线上的点做 chkmax。

![](https://cdn.luogu.com.cn/upload/image_hosting/ha4m893k.png)

进一步，每个限制支配的区域是一个三角形。考虑以限制为主体做 DP。

将所有限制按 $x_i$ 升序排序。记 $f_i$ 为钦定保留第 $i$ 个限制，只考虑 $(-\infty,x_i]$ 中物品的最大得分。

转移枚举一个 $j<i$ 表示 $i$ 前面上一个保留的限制是 $j$，要求 $i,j$ 的支配范围不存在包含关系。只要求出 $w(j,i)$ 表示 $[j,i]$ 中带限制后物品的总得分，然后将 $f_j+w(j,i)$ 转移到 $f_i$。朴素求 $w$ 是线性的，总复杂度 $O(n^3)$。

考虑优化 $w$ 的计算。我们先联立直线算出两条限制的交点 $(x,y)$，然后对 $x$ 两侧分别算贡献，也就是两个三角形中一段区间的贡献，可以用前缀和预处理。

![](https://cdn.luogu.com.cn/upload/image_hosting/m8uehjbw.png)

精细实现下复杂度是 $O(n^2 \log n)$ 的。

```cpp line-numbers
const int N = 2005;
int n, m, to[N];
struct node {
    int x, w, h;
    explicit node(int a = 0) : x(a) {}
    bool operator< (const node& a) const {return x < a.x;}
} a[2 * N], b[N];
i64 f[N], p[N][2 * N];

void _main() {
    int n1, n2; cin >> n1 >> n2 >> m, n = n1 + n2;
    for (int i = 1; i <= n1; i++) cin >> a[i].x >> a[i].w >> a[i].h;
    for (int i = 1; i <= n2; i++) {
        cin >> a[i + n1].x >> a[i + n1].w >> a[i + n1].h;
        a[i + n1].w = -a[i + n1].w;
    }
    for (int i = 1; i <= m; i++) cin >> b[i].x >> b[i].h;
    sort(a + 1, a + n + 1), sort(b + 1, b + m + 1);
    for (int i = 1; i <= m; i++) 
        for (int j = 1; j <= n; j++) {
            int y = max(0, b[i].h - abs(b[i].x - a[j].x));
            p[i][j] = p[i][j - 1] + 1LL * min(y, a[j].h) * a[j].w; 
        }
    for (int i = 1; i <= m; i++) 
        to[i] = upper_bound(a + 1, a + n + 1, node(b[i].x)) - a - 1;
    fill(f + 1, f + m + 1, -1e18);
    i64 res = 0;
    for (int i = 1; i <= m; i++) {
        f[i] = p[i][to[i]];
        for (int j = 1; j < i; j++) {
            if (abs(b[i].h - b[j].h) > b[i].x - b[j].x) continue;
            int x = (b[i].x + b[j].x + b[j].h - b[i].h);
            if (x >= 0) x /= 2;
            else x = (x - 1) / 2;
            int k = upper_bound(a + 1, a + n + 1, node(x)) - a - 1;
            chkmax(f[i], f[j] + p[j][k] - p[j][to[j]] + p[i][to[i]] - p[i][k]);
        }
        chkmax(res, f[i] + p[i][n] - p[i][to[i]]);
    } cout << res;
}
```
