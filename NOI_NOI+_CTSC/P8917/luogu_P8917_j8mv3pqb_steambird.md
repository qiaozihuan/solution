~~其实今天是温迪的生日，所以我宁可自己想了 2 小时（想歪了）、对着题解学了 1 小时也要学会这道题。~~

使用树形 DP，从孩子往父亲转移。定义 ${dp}_{i,j,l}$ 表示在节点 $i$ 的子树中获取 $j$ 个神瞳，且到达节点 $i$ 时在风场中剩余 $l$ 步（$0 \le l < k$；特别地，$l = 0$ 即不在风场中）时，**回到风场的起点**（特别地，$l = 0$ 时回到当前节点）所需的时间。

::::info

把在风场中的剩余步数加入状态可以出于这两个原因：

- 数据范围提示 $O(nmk)$ 做法。
- 或者，只有父亲往孩子转移时风场起点确定，但这样转移不好描述树上移动。

::::

定义 ${alt}_{i,j,l}$ 为从子节点 $v$ 转移来之前 DP 数组的值。

设当前已有 $h$ 个神瞳，孩子节点贡献 $j$ 个神瞳，由于：

- $l = 0$ 时，从当前点可能爬到 $v$ 并爬回来，对应 ${dp}_{v,j,0} + 2$；
- $l = 0$ 时，从当前点还可能由自己或父亲飞到 $v$ 的子树中并**爬回来**（根据上方的定义，即使是到父亲，我们也直接计算爬回来的花费），对应 $\min_{w=1}^{\min({depth}_i,k)} {({dp}_{v,j,k-w} + k + 1)}$；
- $l > 0$ 时，可能正在从当前点向 $v$ 飞行，也可能在向其它点飞行，前者与上述转移类似，后者对应 ${alt}_{i,h,0} + dp_{v,j,l-1}$。

::::info

对于第一和第三种情况，$dp$ 和 $alt$ 中必有一个取“风场剩余步数”为 $0$，因为由风场向下是连续的一步，不能分叉；至于另一个孩子 $v'$ 也从 $i$（或其父亲）的风场到达的情况，会由上述第二种情况处理。

::::

定义辅助变量 $f$（可以理解为“在 $i$ 点且不在风场中时对应的最优答案”），有如下从孩子 $v$ 到父亲 $i$ 的转移：

$$

f = \begin{cases}
    
    \min({dp}_{v,j,0} + 2, \min_{w=1}^{\min({depth}_i,k)} {({dp}_{v,j,k-w} + k + 1)}) & j \ne 0 \\

    0 & j = 0

\end{cases}

$$
$$

{dp}_{i,j+h,l} = \begin{cases}

    {alt}_{i,h,0} + f & l = 0 \\

    \min({alt}_{i,h,l} + f, {alt}_{i,h,0} + dp_{v,j,l-1}) & l > 0

\end{cases}
$$

边界条件为 $i$ 本身具有神瞳时 ${dp}_{i,1,0} = 0$，否则 ${dp}_{i,0,0} = 0$，其余情况取初始值 $+\infin$。

::::success[Code]
```c line-numbers
#include <stdio.h>
#include <string.h>
#include <stdbool.h>

/*
Alles Gute zum Geburtstag, Venti!
geschrieben von Seabird Starch Gunnhildr am 16. Juni 2026
*/

#define N 2004
#define M 504
#define K 101
#define NE 4009
#define INF 10000000

int n, m, k, q;
struct _edge {
    int to;
    int next;
};
typedef struct _edge edge;
edge edges[NE];
int latest[N], dp[N][M][K], tmp[M][N], culus[N], maxfly[N], ans[NE];
bool wichtig[N];

int maxi(int x, int y) {
    return x > y ? x : y;
}

int mini(int x, int y) {
    return x < y ? x : y;
}

void connect(int from, int to, int eid) {
    edges[eid].to = to;
    edges[eid].next = latest[from];
    latest[from] = eid;
}

void dfs(int cur, int fa) {
    if (wichtig[cur]) {
        dp[cur][1][0] = 0;
        culus[cur] = 1;
    } else {
        dp[cur][0][0] = 0;
        culus[cur] = 0;
    }
    for (int vt = latest[cur]; vt != -1; vt = edges[vt].next) {
        const int v = edges[vt].to;
        if (v == fa) continue;
        maxfly[v] = maxfly[cur] + 1;
        dfs(v, cur);
        for (int j = 0; j <= culus[v] + culus[cur]; j++) {
            for (int l = 0; l < k; l++) tmp[j][l] = INF;
        }
        for (int j = 0; j <= culus[v]; j++) {
            int no_flying;
            if (j == 0) {
                no_flying = 0;  // 无需访问该子树
            } else {
                no_flying = dp[v][j][0] + 2;    // 爬过去，爬回来
                // 飞过当前点，再飞回来
                for (int w = 1; w <= k && w <= maxfly[cur] + 1; w++) {  // 注意从 u 起飞也是可以的
                    no_flying = mini(no_flying, dp[v][j][k - w] + k + 1);   // 后面不计算飞行产生的代价
                }
            }
            for (int h = 0; h <= culus[cur]; h++) {
                for (int l = 0; l < k; l++) {   // l 表示剩余时间，故不取等
                    tmp[h+j][l] = mini(tmp[h+j][l], mini(dp[cur][h][l] + no_flying,
                        (l > 0 ? dp[cur][h][0] + dp[v][j][l-1] : INF)));
                    // 这里不计算飞行产生的代价
                }
            }
        }
        culus[cur] += culus[v];
        for (int j = 0; j <= culus[cur]; j++) {
            for (int l = 0; l < k; l++) dp[cur][j][l] = tmp[j][l]; //mini(dp[cur][j][l], tmp[j][l]);
            // h = 0 也参与了计算，上述两种写法等价
        }
    }
}

int main() {
    memset(latest, -1, sizeof(latest));
    scanf("%d%d%d%d", &n, &m, &k, &q);
    int u,v;
    for (int i = 1; i <= n-1; i++) {
        scanf("%d%d", &u, &v);
        connect(u, v, i<<1);
        connect(v, u, (i<<1)|1);
    }
    for (int i = 0; i < m; i++) {
        scanf("%d", &u);
        wichtig[u] = true;
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= m; j++) {
            for (int l = 0; l <= k; l++) {
                dp[i][j][l] = INF;
            }
        }
    }
    dfs(1, 1);
    for (int i = 1; i <= m; i++) ans[dp[1][i][0]] = i;
    for (int i = 1; i <= (n<<1); i++) ans[i] = maxi(ans[i-1], ans[i]);
    for (int i = 0; i < q; i++) {
        scanf("%d", &u);
        printf("%d\n", ans[u]);
    }
    return 0;
}
```
::::
