### [题目传送门](https://www.luogu.com.cn/problem/P6080)

模拟赛赛时 30min 切掉的猎奇做法，感觉比滑窗好想。

先转化题意：求出 $A$ 中有多少个长为 $K$ 的子串，使得这个子串离散化后的结果与匹配模式串 $B$ 离散化后的结果相同。考虑运用字符串哈希判断相等，于是我们的问题变成了如何求出一个子串离散化后的哈希值，考虑运用线段树维护。

首先维护一个桶 $b$，$b_i$ 表示第 $i$ 个元素有没有出现。对 $b$ 做前缀和，记前缀和数组为 $c$，那么不难想到元素 $i$ 被离散化后的值是 $c_i$。离散化后，考虑如何求哈希值。我们考虑元素 $i$ 对原始哈希值的贡献，显然是 $i\times \sum_{j}B^{x_j}$，其中 $B$ 是进制。那么对于每个 $i$，我们记后面的 $\sum_jB^{x_j}$ 为 $c^{'}_i$，那么 $i$ 对原始哈希值的贡献是 $c^{'}_i$，$i$ 在替换为 $c_i$ 后对现在哈希值的贡献就是 $c_i\times c^{'}_i$，于是新的哈希值就是 $\sum_{i=1}^Sc_i\times c^{'}_i$。上述 $b$、$c$、$c^{'}$ 数组的合并复杂度均为 $O(S)$，所以总时间复杂度为 $O(NS\log N)$，可以通过。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define pb push_back
#define gc getchar
typedef long long ll;
const int N = 1e5 + 10, mod = 1e9 + 7, B = 29;
int a[N], n, k, s;
ll pw[N];
struct node
{
    int b[26], c[26], len;
    ll c1[26], hs1;
    friend node operator + (const node &n1, const node &n2)
    {
        node n3 = (node){{0}, {0}, n1.len + n2.len, {0}, 0};
        for(int i = 1;i <= s;++i)
        {
            n3.b[i] = n1.b[i] | n2.b[i];
            n3.c[i] = n3.c[i - 1] + n3.b[i];
            n3.c1[i] = (n3.c1[i] + n1.c1[i] * pw[n2.len] % mod + n2.c1[i]) % mod;
        }
        for(int i = 1;i <= s;++i) n3.hs1 = (n3.hs1 + n3.c1[i] * n3.c[i] % mod) % mod;
        return n3;
    }
}ST[N << 2];
il void push_up(int ind)
{
    ST[ind] = ST[ind << 1] + ST[ind << 1 | 1];
}
il void build(int ind, int l, int r)
{
    ST[ind].len = r - l + 1;
    if(l == r)
    {
        ST[ind].b[a[l]] = 1;
        ST[ind].c1[a[l]] = 1;
        return;
    }
    int mid = (l + r) >> 1;
    build(ind << 1, l, mid);
    build(ind << 1 | 1, mid + 1, r);
    push_up(ind);
}
il node ask(int ind, int l, int r, int tl, int tr)
{
    if(tl <= l && r <= tr) return ST[ind];
    int mid = (l + r) >> 1;
    if(tl <= mid && tr > mid) return ask(ind << 1, l, mid, tl, tr) + ask(ind << 1 | 1, mid + 1, r, tl, tr);
    if(tl <= mid) return ask(ind << 1, l, mid, tl, tr);
    return ask(ind << 1 | 1, mid + 1, r, tl, tr);
}
vector<int> ans;
int b[N], c[30];
il int read()
{
    char ch = gc();
    while(ch < 48 || ch > 57) ch = gc();
    int x = 0;
    while(48 <= ch && ch <= 57)
    {
        x = (x << 1) + (x << 3) + ch - 48;
        ch = gc();
    }
    return x;
}
int main()
{
    cin >> n >> k >> s;
    for(int i = 1;i <= n;++i) a[i] = read();
    for(int i = 1;i <= k;++i)
    {
        b[i] = read();
        c[b[i]] = 1;
    }
    pw[0] = 1;
    for(int i = 1;i <= n;++i) pw[i] = pw[i - 1] * B % mod;
    for(int i = 1;i <= s;++i) c[i] += c[i - 1];
    ll p1 = 0;
    for(int i = 1;i <= k;++i) p1 = (p1 * B % mod + c[b[i]]) % mod;
    build(1, 1, n);
    for(int x = 1;x + k - 1 <= n;++x)
    {
        node tmp = ask(1, 1, n, x, x + k - 1);
        if(tmp.hs1 == p1) ans.pb(x);
    }
    cout << ans.size() << "\n";
    for(auto i : ans) cout << i << "\n";
    return 0;
}
```
