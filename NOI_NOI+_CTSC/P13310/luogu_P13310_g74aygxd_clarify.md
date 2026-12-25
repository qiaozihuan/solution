提供一个深搜与树形 DP 的解法。对于每个节点，维护红色和蓝色两种状态。对于每种状态，我们维护以下几个参数：
1. 该颜色时子树方案数。
2. 该颜色连通块包含该节点的**连通块大小**在所有方案中的大小**和**。
3. 该颜色子树内所有**红色**连通块大小平方和的总和。
4. 该颜色子树内所有**蓝色**连通块大小平方和的总和。
5. 该颜色所有方案中**该节点所在红色连通块大小** $\times$ **子树中蓝色连通块大小**的**平方和**的**累加和**。
6. 该颜色子树内所有方案权值之和。

对节点初始化时，对于红（蓝）色节点而言，连通块大小、连通块平方和为 1，为有效色。蓝（红）色设为 0，状态方案数为 0，初始权值为 0，为无效色。对于蓝（红）色节点则同上处理有效色和无效色。对于无色节点则均设为有效色状态即可。

进行子树合并，即对于节点 $u$，将子节点 $v$ 的状态合并回 $u$ 时，合并同色和异色情况分别讨论：
1. 同色合并：即 $u$ 和 $v$ 都是红色时，原本各自属于不同的红色连通块，合并后成为一个更大的红色连通块，大小为两者连通块大小之和。要完成的操作依次为：新的红色方案数 $cntR$ 乘积增加、红色连通块大小和增加、红色平方和 $sumA_R$ 增加、蓝色平方和**累加子树部分**、权值**各独立项累加**，即分别合并单侧的贡献加上合并红块带来的交叉贡献、最后更新相关交叉累加项。蓝色合并操作类似。
2. 异色隔离：即 $u$ 为红色 $v$ 为蓝色，需做分离，要完成的操作则依次为：红色连通块大小不变、方案数为红色和蓝色的排列组合 $cpR_u * cntB_v$、红色平方和累加子树红色部分、蓝色平方和累加子树蓝色部分、权值部分各自累加、最后更新交叉累加项。颜色相反操作类似。

最终根节点的所有方案权值总和即为答案。

Code:
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MOD = 998244353;
const int MAXN = 2000005, MAXM = 2 * MAXN;
static int n;
static string s;
static int stk[MAXM], pos;
static int cntR[MAXN], cntB[MAXN], cpR[MAXN], cpB[MAXN], sumAR[MAXN], sumAB[MAXN], sumBR[MAXN], sumBB[MAXN], csRBR[MAXN], csRBB[MAXN], wR[MAXN], wB[MAXN];
static int e[MAXM], ne[MAXM], h[MAXN], idx;

inline void add(int u, int v)
{
    e[idx] = v, ne[idx] = h[u], h[u] = idx++;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin >> n;
    memset(h, -1, sizeof h);
    for (int i = 1; i < n; i ++)
    {
        int u, v;
        cin >> u >> v;
        add(u, v), add(v, u);
    }
    cin >> s;
    stk[pos++] = 1;
    stk[pos++] = 0;
    while (pos)
    {
        int pnt = stk[--pos];
        int u = stk[--pos];
        if (u > 0)
        {
            stk[pos++] = -u;
            stk[pos++] = pnt;
            for (int i = h[u]; i != -1; i = ne[i])
            {
                int v = e[i];
                if (v == pnt)
                    continue;
                stk[pos++] = v;
                stk[pos++] = u;
            }
        }
        else
        {
            u = -u;
            char c = s[u - 1];
            if (c == 'r')
            {
                cntR[u] = cpR[u] = sumAR[u] = 1;
                sumBR[u] = wR[u] = csRBR[u] = cntB[u] = cpB[u] = sumAB[u] = sumBB[u] = wB[u] = csRBB[u] = 0;
            }
            else if (c == 'b')
            {
                cntB[u] = cpB[u] = sumBB[u] = 1;
                sumAB[u] = wB[u] = csRBB[u] = cntR[u] = cpR[u] = sumAR[u] = sumBR[u] = wR[u] = csRBR[u] = 0;
            }
            else
            {
                cntR[u] = cpR[u] = sumAR[u] = 1;
                cntB[u] = cpB[u] = sumBB[u] = 1;
                sumBR[u] = wR[u] = csRBR[u] = 0;
                sumAB[u] = wB[u] = csRBB[u] = 0;
            }
            for (int i = h[u]; i != -1; i = ne[i])
            {
                int v = e[i];
                if (v == pnt)
                    continue;
                int cRv = cntR[v], cBv = cntB[v];
                int cpRv = cpR[v], cpBv = cpB[v];
                int sumARv = sumAR[v], sumABv = sumAB[v];
                int sumBRv = sumBR[v], sumBBv = sumBB[v];
                int csRv = csRBR[v], csBv = csRBB[v];
                int wRv = wR[v], wBv = wB[v];

                int ocntR = cntR[u], ocntB = cntB[u];
                int ocpR = cpR[u], ocpB = cpB[u];
                int osumAR = sumAR[u], osumAB = sumAB[u];
                int osumBR = sumBR[u], osumBB = sumBB[u];
                int ocsR = csRBR[u], ocsB = csRBB[u];
                int owR = wR[u], owB = wB[u];

                ll ncntR = (ll)ocntR * ((cRv + cBv) % MOD) % MOD;
                ll ncpR = ((ll)ocpR * ((cRv + cBv) % MOD) + (ll)ocntR * cpRv) % MOD;
                ll nsumAR = ((ll)osumAR * ((cRv + cBv) % MOD) + (ll)ocntR * ((sumARv + sumABv) % MOD) + 2LL * ocpR % MOD * cpRv % MOD) % MOD;
                ll nsumBR = ((ll)osumBR * ((cRv + cBv) % MOD) + (ll)ocntR * ((sumBRv + sumBBv) % MOD)) % MOD;
                ll ncsR = ((ll)ocsR * ((cRv + cBv) % MOD) + (ll)ocpR * ((sumBRv + sumBBv) % MOD) + (ll)cpRv * osumBR % MOD + (ll)ocntR * csRv) % MOD;
                ll nwR = ((ll)owR * ((cRv + cBv) % MOD) + (ll)ocntR * ((wRv + wBv) % MOD) + (ll)osumAR * ((sumBRv + sumBBv) % MOD) + (ll)osumBR * ((sumARv + sumABv) % MOD) + 2LL * ocsR % MOD * cpRv % MOD + 2LL * ocpR % MOD * csRv % MOD) % MOD;

                ll ncntB = (ll)ocntB * ((cRv + cBv) % MOD) % MOD;
                ll ncpB = ((ll)ocpB * ((cRv + cBv) % MOD) + (ll)ocntB * cpBv) % MOD;
                ll nsumBB = ((ll)osumBB * ((cRv + cBv) % MOD) + (ll)ocntB * ((sumBRv + sumBBv) % MOD) + 2LL * ocpB % MOD * cpBv % MOD) % MOD;
                ll nsumAB = ((ll)osumAB * ((cRv + cBv) % MOD) + (ll)ocntB * ((sumARv + sumABv) % MOD)) % MOD;
                ll ncsB = ((ll)ocsB * ((cRv + cBv) % MOD) + (ll)ocpB * ((sumARv + sumABv) % MOD) + (ll)cpBv * osumAB % MOD + (ll)ocntB * csBv) % MOD;
                ll nwB = ((ll)owB * ((cRv + cBv) % MOD) + (ll)ocntB * ((wRv + wBv) % MOD) + (ll)osumAB * ((sumBRv + sumBBv) % MOD) + (ll)osumBB * ((sumARv + sumABv) % MOD) + 2LL * ocsB % MOD * cpBv % MOD + 2LL * ocpB % MOD * csBv % MOD) % MOD;

                cntR[u] = ncntR % MOD;
                cpR[u] = ncpR % MOD;
                sumAR[u] = nsumAR % MOD;
                sumBR[u] = nsumBR % MOD;
                csRBR[u] = ncsR % MOD;
                wR[u] = nwR % MOD;
                cntB[u] = ncntB % MOD;
                cpB[u] = ncpB % MOD;
                sumBB[u] = nsumBB % MOD;
                sumAB[u] = nsumAB % MOD;
                csRBB[u] = ncsB % MOD;
                wB[u] = nwB % MOD;
            }
        }
    }

    int rt = 1;
    ll res = ((ll)wR[rt] + wB[rt]) % MOD;
    cout << res << "\n";
    return 0;
}
```
