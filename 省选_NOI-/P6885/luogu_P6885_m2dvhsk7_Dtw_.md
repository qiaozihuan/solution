# Solution
考虑最终的最长上升子序列在原序列的位置。

可以考虑枚举答案序列中的数在原序列出现的最早位置。

那这样答案序列就成了在原序列中以一个数开头的最长上升子序列，以及以这个数开头的最长下降子序列。但是要考虑方案数，我们发现如果长度一样那么将答案数相加，否则拿最大的长度的方案数去更新。我们可以倒着枚举，这样就可以处理出子序列长度，但这样还是 $O(n^2)$ 的，所以考虑优化。

怎么优化呢？发现 DP 的时候有区间取最大值，容易想到用权值线段树维护，但是值域很大，所以要离散化。

# Code
细节看代码。

```cpp
#include<bits/stdc++.h>

using namespace std;

#define endl '\n' 

#define int long long

#define fi first
#define se second

#define pii pair<int, int>

#define fst ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);

const int INF = 0x3f3f3f3f3f3f3f3f;

const int P = 1e9 + 7;

const int N = 2e5 + 10;

int n, a[N], b[N], f[N], g[N], fcnt[N], gcnt[N];

struct Node
{
   int len, cnt;
};

void push_up(Node &x, Node &y, Node &z)
{
    if(z.len == y.len)
    {
        x.len = y.len;
        x.cnt = y.cnt + z.cnt;
        x.cnt %= P;
    }
    else if(y.len > z.len) x = y;
    else x = z;
}

// 板子

struct SEG_T
{
    Node tr[N<<2];
    
    #define lson (rt << 1)
    #define rson (rt << 1 | 1)
    #define mid (l + r) / 2

    void build(int rt, int l, int r)
    {
        if(l == r)
        {
            tr[rt] = {0, 0};
            return;
        }
        build(lson, l, mid), build(rson, mid + 1, r);
        push_up(tr[rt], tr[lson], tr[rson]);
    }

    void update(int rt, int l, int r, int p, int v, int w)
    {
        if(l == r)
        {
        	Node o = {v, w};
            push_up(tr[rt], tr[rt], o);
            return;
        }
        if(p <= mid) update(lson, l, mid, p, v, w);
        else update(rson, mid + 1, r, p, v, w);
        push_up(tr[rt], tr[lson], tr[rson]);
    }

    Node query(int rt, int l, int r, int sp, int ep)
    {
        if(sp <= l && r <= ep) return tr[rt];
        if(sp > mid) return query(rson, mid + 1, r, sp, ep);
        if(ep <= mid) return query(lson, l, mid, sp, ep);
        auto L = query(lson, l, mid, sp, ep), R = query(rson, mid + 1, r, sp, ep);
        Node res;
        push_up(res, L, R);
        return res;
    }
}T[2];

inline int fpm(int a, int n)
{
    int res = 1;
    while(n)
    {
        if(n & 1) res = res * a % P;
        a = a * a % P;
        n /= 2;
    }
    return res;
}

signed main()
{
    freopen("c.in", "r", stdin);
    freopen("c.out", "w", stdout);
    fst
    cin >> n;
    for(int i=1; i<=n; i++)
    {
        cin >> a[i];
        b[i] = a[i];
    }
    // 离散化
    sort(b+1, b+n+1);
    int len = unique(b+1, b+n+1) - b - 1;
    for(int i=1; i<=n; i++)
        a[i] = lower_bound(b+1, b+len+1, a[i]) - b;
    int maxn = 0;
    // 初始化
    // T[0] 维护上升
    // T[1] 维护下降
    T[0].build(1, 0, len+1);
    T[1].build(1, 0, len+1);
    // 初始化边界，因为一开始一个都不选方案数肯定为 1
    T[0].update(1, 0, len+1, len+1, 0, 1);
    T[1].update(1, 0, len+1, 0, 0, 1);
    Node ans = {0, 1};
    for(int i=n; i>=1; i--) // 倒序枚举
    {
        auto x = T[0].query(1, 0, len+1, a[i]+1, len+1); // 从比我大的里选
        f[i] = x.len + 1; // 大的长度 + 我这一位
        fcnt[i] = x.cnt;
        auto y = T[1].query(1, 0, len+1, 0, a[i]-1); // 从比我小的里选
        g[i] = y.len + 1;
        gcnt[i] = y.cnt;
        Node o = {f[i] + g[i] - 1, fcnt[i] * gcnt[i] % P};
        push_up(ans, ans, o); // 更新 ans
        // 修改
        T[0].update(1, 0, len+1, a[i], f[i], fcnt[i]);
    	T[1].update(1, 0, len+1, a[i], g[i], gcnt[i]);
	}
    cout << ans.len << " " << ans.cnt * fpm(2, n - ans.len) % P;
    return 0;
}
```
