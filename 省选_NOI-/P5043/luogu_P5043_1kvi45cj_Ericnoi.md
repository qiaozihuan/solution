# P5043 题解

介绍一种 $O(nm)$ 的做法。

# 分析

先来考虑有根树的哈希，这里介绍[一种好写且卡不掉的树哈希](https://peehs-moorhsum.blog.uoj.ac/blog/7891)。令 $f(u)=1+\sum_{v\in son(u)}g(f(v))$。其中 $g$ 是整数到整数的映射。$f(root)$ 即为最后的哈希值。

再来扩展到无根树。显然两个无根树 $S$ 和 $T$ 同构的充要条件是 $\{f_S(i)|i\in[1,n]\} = \{f_T(i)|i\in[1,n]\}$。注意到上面的式子是容易换根的，所以我们可以把两个集合中的所有值求出来。然后把集合里的所有值异或起来丢进 `unordered_map` 里维护就行了。

# 代码

```cpp
#include <bits/stdc++.h>
// #define int long long
#define loop(i, a, b) for(int i = (a) ; i <= (int)(b) ; i++)
#define rloop(i, a, b) for(int i = (a) ; i >= (int)(b) ; i--)
#define chkmax(a, b) (a = max(a, (b)))
#define chkmin(a, b) (a = min(a, (b)))
#define mid (((l) + (r)) >> 1)
#define lowbit(x) ((x) & (-(x)))
using namespace std;
using ull = unsigned long long;
const int N = 50 + 5;
const ull mask = mt19937_64(time(0))();
int m, n;
ull dp1[N], dp2[N];
vector<int> a[N];
ull g(ull x) {
    return (x ^= mask, x ^= x << 13, x ^= x >> 7, x ^= x << 17) ^ mask;
}
void dfs1(int u, int f) {
    dp1[u] = 1;
    for(int v : a[u]) {
        if(v == f) continue;
        dfs1(v, u);
        dp1[u] += g(dp1[v]);
    }
}
void dfs2(int u, int f) {
    for(int v : a[u]) {
        if(v == f) continue;
        dp2[v] = dp1[v] + g(dp2[u] - g(dp1[v]));
        dfs2(v, u);
    }
}
ull get_hsh() {
    ull res = 0;
    dfs1(1, 0), dp2[1] = dp1[1], dfs2(1, 0);
    loop(i, 1, n) res ^= dp2[i];
    return res;
}
void solve() {
    cin >> m;
    unordered_map<ull, int> mp;
    loop(i, 1, m) {
        cin >> n;
        loop(i, 1, n) a[i].clear();
        for(int i = 1, f ; i <= n && cin >> f ; i++) if(f != 0) a[f].push_back(i), a[i].push_back(f);
        ull hsh = get_hsh();
        if(!mp[hsh]) mp[hsh] = i;
        cout << mp[hsh] << '\n';
    }
}
signed main() {
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    // int t; cin >> t; while(t--)
    solve();
    return 0;
}

```
