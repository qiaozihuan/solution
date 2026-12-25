# [P3109](https://www.luogu.com.cn/problem/P3109) 题解

**喵！**

这道题我研究了好久，所以来写篇题解记录一下。

题意讲述的很直白了，这里就不说了。

## 正文开始！

看到“树”和“方案数”自然想到 dp。

首先最朴素的状态是容易想出的，设 $dp_{u,S}$ 表示我们已经考虑 $u$ 号节点，并且 $u$ 向上的 $4$ 个祖先填的是 $S$ 这个状态时，它子树内共有多少方案数。但我们发现这个 dp 没啥前途啊，这时你发现若是钦定几个条件一定不合法时方案数是好求的，所以我们考虑容斥。

具体的，我们可以先算合法的方案数，最后再用总方案数减去合法的方案数，此处合法数以容斥和的形式由 dp 得到。当我们选择好钦定 $x$ 个条件后，其对答案的贡献就要乘上系数 $(-1)^x$。可是枚举钦定哪几个条件是不可接受的，那我们继续考虑 $dp$ 这个思路。类似的，我们设 $dp_{u,S}$ 表示我们已经考虑 $u$ 号节点，并且**根据我们已经钦定违反的若干条件**，$u$ 向上的若干个祖先（不包括 $u$）已经确定了要填的是 $S$，对答案的**贡献**有多少。可若是在转移时一个个枚举儿子的状态并合并，那时间就又爆炸了。

这时我们发现一个约束最多让 $5$ 个点确定，所以 $S$ 的总个数是 $O(n+m)$ 级别的，我们很多时候枚举的状态都是无效的，那有没有什么数据结构或者是优化方式，可以在保证时间的情况下既能只保留有效状态，又能支持合并两个节点的答案呢？哎，还真有，那就是**字典树**。

我们考虑对于每个节点建立一颗字典树来维护有效状态，这样是 $O(n+m)$。那在字典树上该如何判断 $u$ 的 $S$ 和我们 $u$ 的儿子 $v$ 的 $T$ 是可以合并的呢？这时我们将 $S$ 设为包含 $u$ 的向上的若干个祖先的状态就会好做很多。这样的话，就有两种情况，一是 $S$ 是 $T$ 前缀，即 $u$ 直接沿用了 $v$ 确定的状态；二是 $T$ 是 $S$ 的前缀，即 $u$ 在 $v$ 条件的基础上又加入了若干条件。这在字典树上是好处理的，我们只用在合并时，记录当前节点一直到其字典树上的祖先，也就是**节点的前缀的 dp 之和**即可。

最后因为字典树里我们记录的是包含 $u$ 的状态，所以最后还要将 $u$ 的所有字典树里的子树全加起来，还需做一次普通的合并。还有一种情况 $u$ 可以没有限制，所以还要加上原来根的 dp 的 $10$ 倍。
这时我们发现了一个小问题，那就是当合并时只有一边为空，那就要给另外一边整体乘上其的前缀的 dp 之和。其实这不是个问题，只需要类似于线段树的，我们记录一个乘法懒标记即可。

时间复杂度 $\text{O}(n+m)$，空间复杂度 $\text{O}(n+m)$。但注意有字符集和字符串长度等巨大常数。

---

讲的还是很抽象，还是看代码吧：

```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 3e5 + 5, Mod = 1234567;

int n, m, pw = 1, r[N]; // pw 总方案数，r[] 每个节点对应的字典树上的根
vector<int> g[N];
vector<string> v[N]; // 每个节点的限制

struct Trie{ // 还是喜欢把数据结构封装
    int tot, dp[N], tag[N], tr[N][15]; // dp[] 字典树节点上的 dp

    void nw(int &u){ // 新建节点
        if(u){
            return;
        }
        u = ++tot;
        tag[u] = 1;
    }
    
    void f(int u, int x){ // 打标记
        dp[u] = dp[u] * x % Mod;
        tag[u] = tag[u] * x % Mod;
    }

    void Down(int u){ // 下传标记
        for(int i = 0; i < 10; ++i){
            if(tr[u][i]){
                dp[tr[u][i]] = dp[tr[u][i]] * tag[u] % Mod;
                tag[tr[u][i]] = tag[tr[u][i]] * tag[u] % Mod;
            }
        }
        tag[u] = 1;
    }

    void Insert(int rt, const string &s){ // 加入新节点
        for(auto x : s){
            int c = x - '0';
            nw(tr[rt][c]);
            rt = tr[rt][c];
        }
        dp[rt] = Mod - 1; // 初始满足一个不合法配置，贡献为 -1
    }

    int Work(int u, int v, int s1, int s2){ // s1 u 祖先上的权值和，s2 v 祖先上的权值和，记录这两个的原因是其都为目前的前缀，且只能从前缀转移
        if(u > v){ // 保证 u < v，使得后面只用判断 u
            swap(u, v);
            swap(s1, s2);
        }
        if(!u){ // 如果一侧没有了，就给另外的一侧打标记
            f(v, s1);
            return v;
        }
        Down(u), Down(v); 
        s1 = (s1 + dp[u]) % Mod, s2 = (s2 + dp[v]) % Mod; // 更新权值和
        dp[u] = (dp[u] * s2 + dp[v] * s1 - dp[u] * dp[v] % Mod + Mod) % Mod; // 将两边的新答案合并起来，可这时 dp[u] * dp[v] 多算了一次，要减掉
        for(int i = 0; i < 10; ++i){ // 合并
            if(tr[u][i] || tr[v][i]){
                tr[u][i] = Work(tr[u][i], tr[v][i], s1, s2);
            }
        }
        return u;
    }

    int Merge(int u, int v){ // 合并同一节点的状态只用累加即可
        if(!u || !v){
            return u + v;
        }
        Down(u), Down(v);
        dp[u] = (dp[u] + dp[v]) % Mod;
        for(int i = 0; i < 10; ++i){
            tr[u][i] = Merge(tr[u][i], tr[v][i]);
        }
        return u;
    }

    int M(int u){ // 将 u 的所有字典树里的子树全合并，这样才不包括 u
        Down(u);
        int rt = 0;
        for(int i = 0; i < 10; ++i){
            rt = Merge(rt, tr[u][i]);
        }
        nw(rt);
        dp[rt] = (dp[rt] + dp[u] * 10) % Mod; // 还要加上没有限制的情况
        return rt;
    }
}T;

void dfs(int u){ // 树形 dp 主体
    for(int v : g[u]){
        dfs(v);
    }
    T.nw(r[u]);
    T.dp[r[u]] = 1; // 没有条件时贡献为 1
    for(auto s : v[u]){ // 将 u 节点的条件插入字典树，初始权值均为 -1，即满足一个
        T.Insert(r[u], s);
    }
    for(int v : g[u]){ // 合并子树
        r[u] = T.Work(r[u], r[v], 0, 0);
    }
    r[u] = T.M(r[u]); // 转为不包括 u 的状态
}

signed main(){
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n >> m;
    for(int i = 2, x; i <= n; ++i){
        cin >> x;
        x++; // 这边统一转成 1 开始的了
        g[x].push_back(i);
    }
    for(int i = 1, u; i <= m; ++i){
        string s;
        cin >> u >> s;
        u++;
        v[u].push_back(s);
    }
    dfs(1);
    for(int i = 1; i <= n; ++i){ // 总方案数
        pw = 10 * pw % Mod;
    }
    cout << (pw - T.dp[r[1]] + Mod) % Mod; // 1 号节点没有父亲，所以为只能为根的状态
    return 0;
}
```

管理审核辛苦了！
