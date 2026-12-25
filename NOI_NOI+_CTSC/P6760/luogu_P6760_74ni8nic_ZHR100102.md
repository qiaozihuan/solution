[Blog](https://www.cnblogs.com/zhr0102/p/19749909)

简单题。

异或运算与加法运算之间显然没有分配律，也就是说我们必须直接求出每个数对 $f(u, v)$ 的值。

根据中位数，自然地想到“01 转化”的套路。具体而言，我们枚举中位数 $\mathrm{median}$，令 $\ge \mathrm{median}$ 的数变为 $+1$，而 $< \mathrm{median}$ 的数变为 $-1$。如果此时 $A$ 要成为中位数，那么必须满足 $\sum_{x\in S_u}x+\sum_{y\in S_v}y \in \{1, 2\}$。注意此处要特判 $u = v$ 的情况。

显然可以钦定 $A$ 所在的碗为 $u$，然后快速查询所有符合要求的 $v$ 集合。再加上枚举中位数时集合总和的数值改变，可以使用链表来维护这些操作。总共只有 $O(m^2)$ 个数对，因此均摊下来总体复杂度为 $O(nm\log nm + m^2)$。


```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int M = 1e4 + 5, N = 505;
int m, n[M], a[M][N], sm[M], lkid[M];
ll ans[M];
struct Info{
    int val, bl, pos;
    bool operator < (const Info & t) const {
        if(val != t.val) return (val < t.val);
        if(bl != t.bl) return (bl < t.bl);
        return (pos < t.pos);
    }
} b[N * M];

struct Node{
    int pre, nxt = 0, id;
};
struct Linklist{
    int h[2 * N], idx;
    Node lk[2 * M];
    void build()
    {
        for(int i = 0; i < 2 * N; i++) h[i] = ++idx;
        for(int i = 1; i <= m; i++) lkid[i] = ++idx;
    }
    void insert(int x, int u)
    {
        lk[lkid[u]] = {h[x], lk[h[x]].nxt, u};
        lk[lk[lkid[u]].nxt].pre = lkid[u];
        lk[h[x]].nxt = lkid[u];
    }
    void del(int u)
    {
        lk[lk[lkid[u]].pre].nxt = lk[lkid[u]].nxt;
        lk[lk[lkid[u]].nxt].pre = lk[lkid[u]].pre;
        lk[lkid[u]].nxt = lk[lkid[u]].pre = 0;
    }
} lk_1;

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int idx = 0;
    cin >> m;
    lk_1.build();
    for(int i = 1; i <= m; i++)
    {
        cin >> n[i];
        for(int j = 1; j <= n[i]; j++)
            cin >> a[i][j];

        sort(a[i] + 1, a[i] + n[i] + 1);

        for(int j = 1; j <= n[i]; j++)
            b[++idx] = {a[i][j], i, j};

        sm[i] = -n[i];
        lk_1.insert(sm[i] + N, i);

        ans[i] ^= (2 * i + a[i][(n[i] + 1) / 2]);
    }

    sort(b + 1, b + idx + 1);
    for(int i = idx; i >= 1; i--)
    {
        int val = b[i].val, bl = b[i].bl, pos = b[i].pos;
        lk_1.del(bl);
        sm[bl] += 2;
        lk_1.insert(sm[bl] + N, bl);

        auto cal = [&] (ll SMY) -> void {
            for(int p = lk_1.lk[lk_1.h[SMY + N]].nxt; p ; p = lk_1.lk[p].nxt)
            {
                int v = lk_1.lk[p].id;
                if(v == bl) continue;
                ll con = val + bl + v;
                ans[bl] ^= con;
                ans[v] ^= con;
            }        
        };
        cal(1 - sm[bl]);
        cal(2 - sm[bl]);
    }
    for(int i = 1; i <= m; i++) cout << ans[i] << "\n";
    return 0;
}
```
