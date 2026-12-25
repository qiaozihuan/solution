## 思路

这是一道非常有训练价值的题目。不过我花了一下午去想这个问题，着实是模拟赛挂分太多有点唐。

我感觉我这个做法是题解中比较简单的，适合刚刚开始做 Ynoi Easy Round 的萌新（\_saltfish\_ 评价：这个做法感觉还是很顺畅的）。

首先原题意比较鬼畜，我们需要转化一下题意。

我们考虑对于原题意中的 $N(w,d)$，怎样的 $N(w',d')$ 可以满足 $N(w',d')\subseteq N(w,d)$？

首先毋庸置疑，$w'$ 必须在以 $w$ 为根的子树中，且 $w,w'$ 之间距离不大于 $d$（要不然就会产生 $w'\in N(w',d'),w'\not\in N(w,d)$ 的情况了）。

光这一点限制是不够的，令 $x$ 表示 $w,w'$ 之间的距离。则若 $d'>d-x$，则位于以 $w'$ 为根的子树中，距离 $w'$ 为 $d'$ 的点，包含在 $N(w',d')$ 中，却不包含在 $N(w,d)$ 中，不满足子集的条件。然后可以证明这两个性质组合在一起，是原题意中限制的充要条件。

于是 $w'$ 一个点，可以产生 $d-x+1$ 的贡献。更进一步，我们发现**这个贡献和深度分层是等价的**。换句话说，相当于说 $w'$ 这个点，给接下来每一层都会造成 $1$ 个单位的贡献，只是询问的 $N(w,d)$ 只会用到其中的 $d-x+1$ 层罢了，而这个 $-x$ 是 $w$ 到 $w'$ 的深度影响，这启发我们用数据结构维护深度贡献。

于是就好办了，我们维护一个深度为下标的数据结构储存贡献，对于每一个点 $i$，我们预先求出这个点的高度 $h_i$（就是令这个点深度为 $0$，子树的最大深度）和深度 $\text{dep}_i$，令这个数据结构内区间 $[\text{dep}_i,\text{dep}_i+h_i]$ 的位置加上 $1$,表示加入这个点的贡献。每次查询的时候就是 $[\text{dep}_w, \text{dep}_w+d]$ 位置的和。

这个数据结构需要支持区间加区间求和，使用线段树估计会卡常，我们换成树状数组。

但是这样子会有一个遗留问题，跨子树的贡献难以清空，如果你选择区间赋值的话就又需要线段树了，如果选择暴力清空，只能用树上启发式合并，这样至少需要 $O((n + m)\log^2 n)$ 的时间复杂度，难以通过本题。

吃饭的时候，我突然想到，何必纠结于一定要清空呢，我们只要剔除了不在子树中的贡献，不是一样的吗？我们考虑求和是具有可减性的，我们进入一个点的时候，记录一下询问区间原有的值，在即将回溯的时候我们回答询问，**查询到的区间和减去这个原有的值**，这样和清空整个树状数组是等价的。

时间复杂度 $O((n+m)\log n)$，开个快读和 O2 就可以通过本题。代码实现比较清真。

## 代码

不得不说结构化绑定是真的好用，可惜的是这个特性 C++ 17 才加入。

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 2e6 + 5;
int n, m;
vector<int> g[N];

namespace FastIO{
    static char buf[100000],*p1=buf,*p2=buf;
    #define gc p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++;
    inline int read() {int res=0,w=0; char c=gc; while (!isdigit(c)) c=gc; while (isdigit(c)) res=(res<<1)+(res<<3)+(c^48),c=gc; if (w) res=-res; return res;}
    inline void write(int x) {static int sta[35],top=0; do {sta[top++]=x%10,x/=10;}while (x); while (top) putchar(sta[--top]+48); putchar('\n');}
};
using FastIO::read, FastIO::write;

struct Fenwick {
    int tree[N];
    void update(int p, int v) {
        for(;p<=(n << 1);p += lowbit(p)) tree[p] += v;
    }
    int query(int p) {
        int ans = 0;
        for(;p;p -= lowbit(p)) ans += tree[p];
        return ans;
    }
};

struct ExFenwick {
    Fenwick t1, t2;
    void update(int l, int r, int v) {
        t1.update(l, v); t1.update(r + 1, -v);
        t2.update(l, v * l); t2.update(r + 1, -v * (r + 1));
    }
    int query(int l, int r) {
        if (l > r) return 0;
        return (r + 1) * t1.query(r) - t2.query(r) - l * t1.query(l - 1) + t2.query(l - 1);
    }
} t1;

struct query_node {
    int w, id, ytxy;
};

vector<query_node> queries[N];
int dep[N], height[N], answer[N];

void dfs1(int u, int fa){
    dep[u] = dep[fa] + 1;
    for(int v : g[u]){
        dfs1(v, u);
        height[u] = max(height[u], height[v] + 1);
    }
}

void dfs2(int u){
    for(auto& [w, id, ytxy] : queries[u]){
        ytxy = t1.query(dep[u], dep[u] + w);
    }
    t1.update(dep[u], dep[u] + height[u], 1);
    for(int v : g[u]) dfs2(v);
    for(auto& [w, id, ytxy] : queries[u]){
        answer[id] = t1.query(dep[u], dep[u] + w) - ytxy;
    }
}

signed main(){
    n = read(), m = read();
    for(int i=2;i<=n;i++){
        int f = read();
        g[f].push_back(i);
    }
    dfs1(1, 0);
    for(int i=1;i<=m;i++){
        int u, w; u = read(), w = read();
        queries[u].push_back({w, i, 0});
    }
    dfs2(1);
    for(int i=1;i<=m;i++) write(answer[i]);
    return 0;
}

// Written by xiezheyuan
```
