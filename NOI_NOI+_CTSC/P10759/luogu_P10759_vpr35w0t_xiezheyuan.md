先 %%% \_saltfish\_。\_saltfish\_太强了想出了正解。

## 思路

首先本题有一个弱化版 P7925。那道题 $O(n^2)$ 是可以做的。

我们在这里简要说一下 P7925 的做法。对于每一个点 $i$，引入一个估价函数 $f(i)$ 表示要想在以 $i$ 为根的子树中获益，则进入子树前至少需要有的钱 / 苹果。

假如我们已经求得了 $f(i)$，那么就好做了。从根节点开始，将子节点丢进一个小根堆中。每次取出 $f(i)$ 最小的，那么这个点可以去完成的。于是我们就加上这个点的贡献，并且将这个点的儿子全部踹进堆中（此处原话引用 \_saltfish\_ 名言）。

所以问题是如何求出 $f(i)$？一个朴素的想法是，我们维护一个堆，将子节点塞到堆中，每次还是走 $f(i)$ 最小的，如果我们获益了（当前钱数大于投入钱数），也就是当前的钱数已经可以满足需求了，那么我们就可以走人了（满足了求 $f(i)$ 的条件），如果这个点的 $f$ 比现在投入钱数大，那么我们就需要抬高投入钱数。

容易发现这个做法是 $O(n^2\log n)$ 的。难以通过本题。

为了优化，我们将求 $f(i)$ 的过程称为对 $i$ 的扩展，将最终扩展到的点集称为边界弧。为什么叫边界弧呢，因为弧上面均被扩展，下面均未被扩展，并且长得像弧（bushi）。

然后每一次扩展的时候，都求了一遍它的子树中某一个点的这个边界弧，十分浪费。于是一个直观的想法就是将边界弧存起来。

还是沿用以前的思路，将边界弧用堆存起来。然后考虑拓展的时候不再重复遍历子树了，而是转而直接使用原本边界弧方式。这一部分需要可并堆。我比较懒，所以就用 pbds 了。

但是这样子，我们很难求出当前的钱数了。这个时候，我们再引入一个 $g(i)$ 表示第 $i$ 个点我们拓展到边界弧可以赚的钱数。那么合并堆的时候，需要加上这一部分的贡献，同时我们在走人之前也需要更新这个 $g(i)$。

合并堆用启发式合并的方法，复杂度就变成了 $O(n\log^2 n)$。可以通过本题。

注意：

1. 要求的是利润，所以需要减去本金。
2. 给出的本金有 $10^{18}$ 级别，经过累加后即使使用 `long long` 也很难承受，建议使用 `__int128`。


## 代码

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define int long long
using namespace std;

const int N = 3e5 + 5;
int n, s;

struct edge{
    int nxt, to;
} g[N << 1];
int head[N], ec, p[N];
__int128 f[N], got[N];

void add(int u, int v){
    g[++ec].nxt = head[u];
    g[ec].to = v;
    head[u] = ec;
}

struct cmp{
    bool operator()(const int &x, const int &y) const {
        return f[x] > f[y];
    }
};

using heap = __gnu_pbds::priority_queue<int, cmp, __gnu_pbds::pairing_heap_tag>;
heap hp[N];

void ytxy(int u){// 拓展 u 节点
    hp[u].push(u);
    int now = 0;
    while(!hp[u].empty()){
        int v = hp[u].top();
        hp[u].pop();
        if(now < f[v]) {
            f[u] += f[v] - now;
            now = f[v];
        }
        if(v == u) {
            now += p[v];
            for(int i=head[v];i;i=g[i].nxt){
                int to = g[i].to;
                hp[u].push(to);
            }
        } else {
            now += got[v];
            if(hp[u].size() < hp[v].size()) hp[u].swap(hp[v]);
            if(u != v) hp[u].join(hp[v]);
        }
        if(now > f[u]) {
            got[u] = now - f[u];
            return;
        }

    }
    f[u] = LLONG_MAX;
}

void dfs(int u, int fa){
    for(int i=head[u];i;i=g[i].nxt){
        int v = g[i].to;
        if(v == fa) continue;
        dfs(v, u);
    }
    ytxy(u);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> s;
    for(int i=1,u;i<=n;i++){
        cin >> p[i + 1] >> u;
        add(u + 1, i + 1);
    }
    dfs(1, 0);
    // for(int i=1;i<=(n + 1);i++) cout << (i - 1) << ' ' << f[i] << '\n';
    heap q;
    __int128 now = s;
    q.push(1);
    while(!q.empty()){
        int u = q.top();
        q.pop();
        if(now < f[u]) break;
        now += p[u];
        // cout << (u - 1) << ' ' << now << '\n';
        for(int i=head[u];i;i=g[i].nxt){
            int v = g[i].to;
            q.push(v);
        }
    }
    cout << (long long)(now - s);
    return 0;
}

// Written by xiezheyuan
```
