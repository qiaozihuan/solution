**比较新手向的简单后缀数组做法。**

先贴一份有详细注释的后缀数组代码。

swap 前的数组意义：

- $sa_i$：排名为 $i$，长度为 $k$ 的子串的编号。
- $x_i$：起点为 $i$，长度为 $k$ 的子串的排名。
- $y_i$：第二关键字排名为 $i$，长度为 $k$ 的子串的起点。

swap 后的数组意义：

- $x_i$：起点为 $i$，长度为 $2k$ 的子串的排名。
- $y_i$：swap 前的 $x_i$。

```cpp
void build() {
    for (int i = 1; i <= n; i++)
        c[x[i] = s[i]]++;
    // 初始只有一个字符时，每个子串的排名就是它的 ascii 码。
    for (int i = 2; i <= m; i++)
        c[i] += c[i - 1];
    // 根据计数排序，求前缀和后，值 x 的排名是 c[x-1]+1 ~ c[x]。
    for (int i = n; i; i--)
        sa[c[x[i]]--] = i;
    // 计数排序倒出来。
    for (int k = 1;; k <<= 1) {
        int num = 0;
        for (int i = n - k + 1; i <= n; i++)
            y[++num] = i;
        // 这些以 i 开头的子串没有第二关键字，排名最先。
        for (int i = 1; i <= n; i++)
            if (sa[i] > k)
                y[++num] = sa[i] - k;
        // 如果排名为 i 的长度为 k 的子串，前面还至少有 k 个字母，那么就可以成为第二关键字接上去。
        // 由于 sa 的定义，这样加入的排名是正确的。
        for (int i = 1; i <= m; i++)
            c[i] = 0;
        for (int i = 1; i <= n; i++)
            c[x[i]]++;
        for (int i = 2; i <= m; i++)
            c[i] += c[i - 1];
        // 将第一关键字丢进数组计数并做前缀和，和前面是同理的。
        for (int i = n; i; i--)
            sa[c[x[y[i]]]--] = y[i];
        // 同理
        swap(x, y);
        // 交换后，y[i] 的定义变为了第一关键字的起始点为 i 的排名。
        x[sa[1]] = num = 1;
        // 初始化，排名为 1 的子串的排名是 1。
        for (int i = 2; i <= n; i++)
            x[sa[i]] = (y[sa[i]] == y[sa[i - 1]] and y[sa[i] + k] == y[sa[i - 1] + k] ? num : ++num);
        // 如果排名为 i 的子串的第一关键字和第二关键字（即排名为 i 的子串后面 k 个字母的子串）
        // 的排名都和前一个子串一样，那么就说明这两个子串相同，无需增加排名。
        m = num;
        // 还有多少个不同的子串。
        if (n == m)
            break;
        // 没有相同的，结束。
    }
}
```

先不考虑题目那一堆按照父亲排名比较啥的，只考虑求出一个单纯的树上后缀排序。

由于节点是起点，根是终点，那么 $u$ 所代表字符串的第二关键字就是 $u$ 的 $k$ 级祖先所代表的字符串（下面代码中的 $f$）；这个第二关键字能接到他的所有 $k$ 级儿子后面（下面代码中的 $d$），结合注释其实已经很好改了。

做完 SA 之后，我们得到了 $x_i$ 数组，即起点为 $i$ 的后缀对应的排名，这些排名里有相同的。

什么时候会出现相同排名的 $a,b$？从这个节点走到根的字符串是一样的，排名才会相同。那么显然 $a$ 的父亲的当前排名也等于 $b$ 的父亲的当前排名。那么题目中的“比较父亲的排名”，等价于“比较从根走到 $a,b$ 节点的字典序，谁小谁先”。那么再做一次计数排序即可解决问题。

**AC Code：**

```cpp
#include <bits/stdc++.h>
#define int long long
#define IOS ios::sync_with_stdio(0), cin.tie(0), cout.tie(0)
using namespace std;
const int N = 5e5 + 10;
int n, f[N], ff[N], dep[N];
vector<int> g[N], d[N];
string s;
namespace SA {
    int m = 122, sa[N], c[N], x[N], y[N];
    void build() {
        for (int i = 1; i <= n; i++)
            c[x[i] = s[i]]++;
        for (int i = 2; i <= m; i++)
            c[i] += c[i - 1];
        for (int i = n; i; i--)
            sa[c[x[i]]--] = i;
        for (int k = 1; k <= n; k <<= 1) {
            int num = 0;
            for (int i = 1; i <= n; i++)
                if (dep[i] < k)
                    y[++num] = i;
            // 往根走都走不到 k 步，他就没有第二关键字。
            for (int i = 1; i <= n; i++)
                for (int j : d[sa[i]])
                    y[++num] = j;
            // 它可以作为每一个 k 级儿子的第二关键字。
            for (int i = 1; i <= m; i++)
                c[i] = 0;
            for (int i = 1; i <= n; i++)
                c[x[i]]++;
            for (int i = 2; i <= m; i++)
                c[i] += c[i - 1];
            for (int i = n; i; i--)
                sa[c[x[y[i]]]--] = y[i];
            swap(x, y);
            x[sa[1]] = num = 1;
            for (int i = 2; i <= n; i++)
                x[sa[i]] = (y[sa[i]] == y[sa[i - 1]] and y[sa[i] + k] == y[sa[i - 1] + k] ? num : ++num);    
            for (int i = 1; i <= n; i++)
                d[i].clear();
            for (int i = 1; i <= n; i++) {
                ff[i] = f[f[i]];
                if (ff[i])
                    d[ff[i]].push_back(i);
            }
            for (int i = 1; i <= n; i++)
                f[i] = ff[i];
            // 细节：不能直接 f[i] = f[f[i]]，除非从叶子往根更新。
            m = num;
            // 有可能最终就是有重复的字符串，不判断。
        }
    }
}
using namespace SA;
void dfs1(int u) {
    for (int v : g[u]) {
        dep[v] = dep[u] + 1;
        dfs1(v);
    }
}
void dfs2(int u) {
    sa[++c[x[u] - 1]] = u;
    // 由于先遍历的先放进 sa，所以不能用减的，只能用前一个加的。
    for (int v : g[u])
        dfs2(v);
}
signed main() {
    IOS;
    cin >> n;
    for (int i = 2; i <= n; i++) {
        cin >> f[i];
        d[f[i]].push_back(i);
        g[f[i]].push_back(i);
    }
    cin >> s;
    s = " " + s;
    dfs1(1);
    build();
    for (int i = 0; i <= m; i++)
        c[i] = 0;
    for (int i = 1; i <= n; i++)
        c[x[i]]++;
    for (int i = 1; i <= m; i++)
        c[i] += c[i - 1];
    dfs2(1);
    for (int i = 1; i <= n; i++)
        cout << sa[i] << " ";
    return 0;
}
```
