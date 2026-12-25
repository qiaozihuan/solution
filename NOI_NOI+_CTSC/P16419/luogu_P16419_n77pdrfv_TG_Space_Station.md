# 前言

建议评紫。

# 思路

我们可以进行邻项交换操作当且仅当邻项之和不超过 $k$，这个条件等价于对于序列中和大于 $k$ 的两个数其相对顺序不能改变。

我们据此可以得到一个有向无环图，不过拓扑序计数没有多项式时间复杂度做法。  

考虑将数字分为 $a_i \le \frac{n}{2}$ 和 $a_i > \frac{n}{2}$ 两部分。对于第一部分通过单调栈加二分求得其“可自由移动区间”，第二部分是不可移动的，它的区间就只有它本身。

容易证明上述区间之间并不可能相交，故它们可根据包含关系构成树形结构，建数后树上统计方案数即可。  

我们仍需注意的是，上述过程中我们完全没有考虑数字重复的情况，实际上这是容易处理的，统计处于同一“可自由移动区间”的同一数字个数，在答案上乘以其阶乘逆元即可解决。

# 代码

```cpp
#include <bits/stdc++.h>
#define fi first
#define se second
#define int long long
using namespace std;

typedef pair<int, int> P;
const int N = 3e5 + 5, mod = 1e9 + 7;
set < P > s;
int fac[N], inv[N];
map < P, int> calc;
int ans, cnt, val[N];
vector <int> edge[N];
int st[N], top, rd[N];
int n, k, a[N], l[N], r[N];
map < pair<P, int>, int > mp;

int qpow(int a, int b)
{
    int r = 1;

    while(b)
    {
        if(b & 1) r = r * a % mod;
        a = a * a % mod;
        b >>= 1;
    }

    return r;
}

int find(int p)
{
    int res = -1, l = 1, r = top, mid;

    while(l <= r)
    {
        mid = (l + r) >> 1;

        if(a[st[mid]] + a[p] > k)
        {
            l = mid + 1;
            res = st[mid];
        }
        else
            r = mid - 1;
    }

    return res;
}

void dfs(int u)
{
    int siz = 0;

    for(auto v : edge[u])
    {
        dfs(v);
        siz += val[v];
    }

    ans = ans * fac[siz + val[u]] % mod * inv[siz] % mod;
    val[u] += siz;
}

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);

    int i;
    ans = 1;
    cin >> n >> k;

    fac[0] = 1;
    for(i = 1; i <= n; i++)
        cin >> a[i], fac[i] = fac[i - 1] * i % mod;
    inv[n] = qpow(fac[n], mod - 2);
    for(i = n - 1; i >= 0; i--)
        inv[i] = inv[i + 1] * (i + 1) % mod;

    for(i = 1; i <= n; i++)
    {
        if(a[i] <= k / 2)
        {
            l[i] = find(i);
            if(l[i] == -1) l[i] = 0;
        }

        while(top && a[st[top]] <= a[i]) top--;
        st[++top] = i;
    }
    top = 0;
    for(i = n; i >= 1; i--)
    {
        if(a[i] <= k / 2)
        {
            r[i] = find(i);
            if(r[i] == -1) r[i] = n + 1;
        }

        while(top && a[st[top]] <= a[i]) top--;
        st[++top] = i;
    }

    for(i = 1; i <= n; i++)
    {
        if(a[i] > k / 2)
        {
            calc[make_pair(i, i)]++;
            continue;
        }

        l[i]++, r[i]--;
        mp[make_pair(make_pair(l[i], r[i]), a[i])]++;
        ans = ans * qpow(mp[make_pair(make_pair(l[i], r[i]), a[i])], mod - 2) % mod;
        calc[make_pair(l[i], -r[i])]++;
    }

    map < P, int > :: iterator it;

    for(it = calc.begin(); it != calc.end(); it++)
    {
        val[++cnt] = (*it).se;
        int L = (*it).fi.fi, R = -(*it).fi.se;
        set < P > :: iterator tp = s.lower_bound(make_pair(L, 0));
        if(tp == s.end()) { s.insert(make_pair(R, cnt)); continue; }
        edge[(*tp).se].push_back(cnt);
        rd[cnt]++;
        if((*tp).se == R) s.erase(tp);
        s.insert(make_pair(R, cnt));
    }

    for(i = 1; i <= cnt; i++)
        if(rd[i] == 0)
            dfs(i);

    cout << ans;
    return 0;
}
```
