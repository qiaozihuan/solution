赛前写一波题解攒攒 rp。真的是神题，膜拜场切之神 zzq！

首先不难设计出一个 dp：$f_{i, j}$ 表示用 $j$ 天游览完前 $i$ 个景点的最大价值，那么转移就很显然了：

$$
f_{i, j} = \max\limits_{i - k \le l \le i - 1} \{ f_{l, j - 1} + \max\limits_{l + 1 \le r \le i} a_r\}
$$

感觉很难优化，不是吗！而且看一手部分分，除了送的 $2k \ge n$ 以外没有给这个 $\mathcal{O} (n ^ 2)$ 做法的部分分！看到 $k \le 100, n \le 10 ^ 5$ 的一档，感觉绝对是 $\mathcal{O} (nk)$。考虑怎么去掉 $t = \left\lceil {\frac{n}{k}}\right\rceil$。手玩发现因为最后要求以最少天数完成所有 $n$ 个景点，所以无论现在是到了前几个景点，都是以尽量少的天数访问完，其他的状态都是无效的。

于是设 $f_i$ 表示以 $t_i = \left\lceil {\frac{i}{k}}\right\rceil$ 天访问完前 $i$ 个景点可以得到的最大价值。怎么转移？难点在于要保证是以 $t_i$ 天访问完。我们考虑枚举 $j$，使第 $t_i$ 天访问了 $j + 1 \sim i$ 个景点。那么这样的 $j$ 只需要满足 $\max(0, i - k) \le j \le i - 1$ 且 $t_j + 1 = t_i$ 即可。于是可以简单 $\mathcal{O}(nk)$。我考场上就是这个神秘做法。

但是你会发现这个非常难优化啊，$t_j + 1 = t_i$ 的限定条件简直没法优化。其实难点就在于要保证最小化天数，剩下的就是一个区间查询的问题。zzq 讲了一个神仙做法：为了最小化天数，我们将转移方程改成 $f_i =  \max\limits_{i - k \le j \le i - 1} \{ f_j + \max\limits_{j + 1 \le l \le i} a_l \} - \infty$，那么肯定会最小化天数了，答案就是 $f_n + t_n \times \infty$。其实这很像二分图最大权匹配里面将原图补成完全二分图的方式有没有！！！

接下来我们设 $g_j$ 在 $i$ 时刻的取值为 $f_j + \max\limits_{j + 1 \le l \le i} a_l$，那么 $f_i = \max\limits_{i - k \le j \le i - 1} g_j - \infty$。考虑从时刻 $i-1$ 推到时刻 $i$ 时 $g$ 的变化量。如果 $g_j < a_i$，那么 $g_j$ 会改变。这相当于让我们找一个值在序列中为最大值的区间范围，这很单调栈。我们维护一个递减的单调栈，现在我们有单调栈中两个点 $u, v$，分别为 $stk_{top - 1}, stk_{top}$，且 $a_u > a_v, a_v \le a_i$。那么对于 $j \in [u, v - 1], g_j$ 要从 $a_v + f_j$ 变成 $a_i + f_j$，相当于 $+ (a_i - a_v)$。于是我们加入 $a_i$ 时，用单调栈求出 $u, v$，将 $[u, v - 1]$ 做一个区间加的修改，然后 $f_i$ 的转移就相当于一个区间查询 $\max$。这个操作用线段树解决。然后这个修改操作均摊下来是 $\mathcal{O} (n)$ 次的，因为每个数只会进入单调栈一次。用一个线段树维护即可。总复杂度 $\mathcal{O} (n \log n)$，好写而且跑得飞快。

每一个踏实且努力的人都值得尊重，感谢 zzq 的讲解。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define lc (p << 1)
#define rc (p << 1 | 1)
using namespace std;
const int N = 1e6 + 5;
const ll inf = 1e12;
int n, k, a[N], t, s[N], top;
ll f[N];

int divu(int x, int y) {
    return (x - 1 + y) / y;
}

namespace SegT{
    ll tr[N << 2], tag[N << 2];
    void pushup(int p) {
        tr[p] = max(tr[lc], tr[rc]); return ;
    }
    void addtag(int p, ll v) {
        tag[p] += v, tr[p] += v; return ;
    }
    void pushdown(int p) {
        if(tag[p]) addtag(lc, tag[p]), addtag(rc, tag[p]);
        tag[p] = 0; return ;
    }
    void modify(int p, int l, int r, int x, int y, ll v) {
        if(x <= l && r <= y) return addtag(p, v);
        pushdown(p);
        int mid = l + r >> 1;
        if(x <= mid) modify(lc, l, mid, x, y, v);
        if(y > mid) modify(rc, mid + 1, r, x, y, v);
        pushup(p); return ;
    }
    void modify(int x, int y, ll v) {
        modify(1, 0, n, x, y, v);
    }
    ll query(int p, int l, int r, int x, int y) {
        if(x <= l && r <= y) return tr[p];
        pushdown(p);
        int mid = l + r >> 1;
        if(x > mid) return query(rc, mid + 1, r, x, y);
        if(y <= mid) return query(lc, l, mid, x, y);
        return max(query(rc, mid + 1, r, x, y), query(lc, l, mid, x, y));
    }
    ll query(int x, int y) {
        return query(1, 0, n, x, y);
    }
} using namespace SegT;

int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    cin >> n >> k; t = divu(n, k);
    for (int i = 1; i <= n; ++i) cin >> a[i];
    for (int i = 1; i <= n; ++i) {
        while(top && a[i] >= a[s[top]]) {
            if(a[i] == a[s[top]]) { top--; continue;}
            modify(s[top - 1], s[top] - 1, a[i] - a[s[top]]);
            top--;
        }
        s[++top] = i;
        modify(i - 1, i - 1, f[i - 1] + a[i]);
        f[i] = query(max(0, i - k), i - 1) - inf;
    }
    cout << f[n] + 1ll * t * inf << "\n";
    return 0;
}
```
