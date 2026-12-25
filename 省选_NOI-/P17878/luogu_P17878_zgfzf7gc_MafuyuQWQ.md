### Solution

一个显然的想法是二分答案 $$X$$，判定是否存在合法删边方案，使得最终连通块权值的中位数至少为 $$X$$。

固定 $$X$$ 后，对每个连通块 $$C$$ 定义贡献

$$
f(C)=
\begin{cases}
+1, & \operatorname{sum}(C)\ge X,\\
-1, & \operatorname{sum}(C)<X.
\end{cases}
$$

于是问题就变成了判定是否存在方案使得删偶数条边使得贡献和大于零。

---

然后对于每个点 $$u$$，考虑它的子树。子树内会删掉一些边，产生两类块：

- **已封闭块**：完全在 $$u$$ 子树内，且不再与 $$u$$ 所在块相连的块；
- **开放块**：包含 $$u$$，并且还可能与父亲相连的块。

定义状态

$$
f_{u,j}=(s,d),
$$

其中：

- $$s$$：当前包含 $$u$$ 的开放块的权值和；
- $$d$$：$$u$$ 子树内已封闭块的总贡献；
- $$j$$：子树内连通块块数的奇偶性。

初始时：$f_{u,0}=(w_u,0), f_{u,1}=(-\infty,-\infty).$

然后考虑转移。

假设已经合并了 $$u$$ 的部分孩子，当前状态为

$(s_u,d_u)\in f_{u,p_u},$

现在考虑孩子 $$v$$，其状态为$(s_v,d_v)\in f_{v,p_v}$。

对边 $$(u,v)$$ 有两种选择。

**不删 $$(u,v)$$**：$$v$$ 的开放块与 $$u$$ 的开放块连在一起：$s'=s_u+s_v, d'=d_u+d_v, p'=p_u\oplus p_v$。

**删 $$(u,v)$$**：$$v$$ 的开放块被封闭，成为一个完整连通块，贡献为

$$
\operatorname{calc}(s_v)=
\begin{cases}
+1, & s_v\ge X,\\
-1, & s_v<X.
\end{cases}
$$

于是 $s'=s_u, 
d'=d_u+d_v+\operatorname{calc}(s_v), 
p'=p_u\oplus p_v\oplus 1.$

把所有孩子合并完后，得到 $f_{u,0}$ 和 $f_{u,1}$。

---
上面的做法是 $O(n^2)$ 的，然后注意到实际上只要记录最大 $d$ 情况下的最大 $s$ 即可。

::::info[证明]
同一奇偶性下切边数 $cnt$ 同奇偶，而

$d \equiv \text{cnt} \pmod 2,$

所以任意两状态的 $d$ 之差为偶数。若 $d_B>d_A$，则 $d_B-d_A\ge 2$。

最终总贡献为

$d+\operatorname{calc}(s),\operatorname{calc}(s)\in\{-1,+1\}.$

故状态 $B$ 最差为

$d_B-1\ge (d_A+2)-1=d_A+1,$

不劣于状态 $A$ 的最好情况 $d_A+1$。因此同 $p$ 下只需保留 $d$ 最大的状态；$d$ 相同时保留 $s$ 最大的。

即

$\boxed{\text{每个 } f_{u,p} \text{ 只需保留 }(d\text{ 最大},\ d\text{ 相同时 }s\text{ 最大})\text{ 的一个状态。}}$

::::


::::info[Code]
```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 100010, inf = 1e18;

int n;
int w[N];
vector<int> g[N], v;
pair<int, int> f[N][2];

bool cmp(pair<int, int> a, pair<int, int> b)
{
    if (a.second != b.second) return a.second > b.second;
	return a.first > b.first;
}

void dfs(int u, int fa, int x) 
{
    f[u][0] = f[u][1] = {-inf, -inf};
    f[u][0] = {w[u], 0};

    for (int v : g[u]) 
	{
        if (v == fa) continue;
        dfs(v, u, x);
        pair<int, int> g[2] = {{-inf, -inf}, {-inf, -inf}};
        for (int pu = 0; pu < 2; pu ++ ) 
		{
            if (f[u][pu].first == -inf) continue;
            auto t = f[u][pu];
            int su = t.first, du = t.second;
            for (int pv = 0; pv < 2; pv ++ ) 
			{
                if (f[u][pu].first == -inf) continue;
                auto b = f[v][pv];
                int sv = b.first, dv = b.second;
                int p1 = pu ^ pv;
                pair<int, int> t1 = {su + sv, du + dv};
                if (g[p1].second < t1.second || (g[p1].second == t1.second && g[p1].first < t1.first)) g[p1] = t1;
                int p2 = pu ^ pv ^ 1;
                int delta = (sv >= x) ? 1 : -1;
                t1 = {su, du + dv + delta};
                if (g[p2].second < t1.second || (g[p2].second == t1.second && g[p2].first < t1.first)) g[p2] = t1;
            }
        }

        for (int p = 0; p < 2; p ++ ) 
            f[u][p] = g[p];
    }
}

bool check(int x) 
{
    dfs(1, 0, x);
    auto t = f[1][0];
    int t_ = t.second + (t.first >= x ? 1 : -1);
    if (t_ > 0) return true;
    
    return false;
}

signed main() 
{
    ios::sync_with_stdio(false);
    cin.tie(0);

    int c, T;
    cin >> c >> T;
    while (T -- ) 
	{
        cin >> n;
        for (int i = 1; i <= n; i ++ ) 
		{
            cin >> w[i];
            g[i].clear();
        }
        for (int i = 1; i < n; i ++ ) 
		{
            int u, v;
            cin >> u >> v;
            g[u].push_back(v);
            g[v].push_back(u);
        }

        int l = -1e18, r = 1e18, p = 0;
        while (l <= r) 
		{
            int mid = l + r >> 1;
            if (check(mid)) p = mid, l = mid + 1;
			else r = mid - 1;
        }

        cout << p << '\n';
	}

    return 0;
}
::::
