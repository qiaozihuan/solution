其实也是 LCT 动态维护边双连通分量。

最开始看上去可能有点懵，但发现显然只有单向加边操作，于是需要考虑是 LCT 维护图论相关的问题。

然后再来看看这个第一眼看上去啥也不是的查询。我们贪心地考虑选最大收益，然后你可以发现一个性质：在排除重复计数的情况下，对于从 $A$ 到 $B$ 路径上的任意一个点，如果存在一组包含这个点的点集，使得从这个点出发，走完一圈点集内的点，还能回到最开始的点，那么这个集合的点肯定是可以全选的。

那么什么时候存在这样的点集呢？显然是一组边双连通分量啦！

于是这个问题就变得简单了：**查询两点间所有边双的权值总和**。由于边双的性质，缩完点剩下的肯定是树，因此瞬间变成路径查和再加个加边和单点修改，全是 LCT 基础操作。

边双的维护方式可以看[我的另一篇题解](https://www.luogu.com.cn/article/kto68uqk)。

代码：
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios :: sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
#define int long long int
using namespace std;
constexpr int N = 2e5 + 9178;

int a[N];

struct LinkAndCut{
    int fa, son[2];
    int val, rev;
    int sum;
    #define fa(x) LCT[x].fa
    #define lson(x) LCT[x].son[0]
    #define rson(x) LCT[x].son[1]
    #define val(x) LCT[x].val
    #define rev(x) LCT[x].rev
    #define sum(x) LCT[x].sum 
}LCT[N];

int UFS[N];

void init(int x){ iota(UFS, UFS + x + 78, 0); }

int find(int x){ return x == UFS[x] ? x : UFS[x] = find(UFS[x]); }

int fat(int x){ return find(fa(x)); }

bool isroot(int x){
    int f = fat(x);
    return !f || (lson(f) != x && rson(f) != x);
}

void pushdown(int x){
    if(rev(x)){
        swap(lson(x), rson(x));
        if(lson(x)) rev(lson(x)) ^= 1;
        if(rson(x)) rev(rson(x)) ^= 1;
        rev(x) = 0;
    }
}

void pushup(int x){
    sum(x) = sum(lson(x)) + sum(rson(x)) + val(x);
}

void rotate(int x){
    int y = fat(x), z = fat(y);
    int k = rson(y) == x;
    if(!isroot(y)) LCT[z].son[rson(z) == y] = x;
    fa(x) = z;
    fa(y) = x;
    LCT[y].son[k] = LCT[x].son[k ^ 1];
    if(LCT[x].son[k ^ 1]) fa(LCT[x].son[k ^ 1]) = y;
    LCT[x].son[k ^ 1] = y;
    pushup(y);
    pushup(x);
}

void splay(int x){
    static int Skirk[N];
    int y = x, top = 0;
    Skirk[++top] = y;
    while(!isroot(y)) Skirk[++top] = y = fat(y);
    while(top) pushdown(Skirk[top--]);
    while(!isroot(x)){
        y = fat(x);
        int z = fat(y);
        if(!isroot(y)) rotate(((rson(z) == y) ^ (rson(y) == x)) ? x : y);
        rotate(x);
    } 
}

void access(int x){
    for (int y = 0; x; y = x, x = fat(x)) splay(x), rson(x) = y, pushup(x);
}

void makeroot(int x){
    x = find(x); access(x); splay(x); rev(x) ^= 1;
}

int findroot(int x){
    x = find(x);
    access(x); splay(x);
    pushdown(x);
    while(lson(x)) pushdown(x), x = lson(x);
    splay(x);
    return x;
}

void split(int x, int y){
    makeroot(x); access(y); splay(y);
}

void merge(int x, int y){
    vector<int> nodes;
    split(x, y);
    function<void(int)> dfs = [&](int u){
        if(!u) return;
        pushdown(u);
        dfs(lson(u));
        nodes.push_back(u);
        dfs(rson(u));
    };
    dfs(y);
    int rep = y;
    for (int v : nodes){
        if (v != rep){
            UFS[v] = rep;
            val(rep) += val(v);
            lson(v) = rson(v) = 0;
            fa(v) = rep;
        }
    }
    lson(rep) = rson(rep) = 0;
    rev(rep) = 0;
    pushup(rep);
}

void link(int x, int y){
    x = find(x), y = find(y);
    if(x == y) return;
    if(findroot(x) != findroot(y)){
        makeroot(x);
        fa(x) = y;
        pushup(y);
    }
    else merge(x, y);
}

void modify(int x, int y){
    int d = y - a[x];
    a[x] = y;
    x = find(x);
    makeroot(x);
    val(x) += d;
    pushup(x);
}

int query(int x, int y){
    x = find(x), y = find(y);
    if(findroot(x) != findroot(y)) return -1;
    split(x, y);
    return sum(y);
}

signed main(){
    LoveCyrene;
    int n, m;
    cin >> n >> m;
    init(n);
    for (int i = 1; i <= n; i++){
        cin >> val(i);
        a[i] = val(i);
    }
    while(m--){
        int opt, x, y;
        cin >> opt >> x >> y;
        if(opt == 1) link(x, y);
        if(opt == 2) modify(x, y);
        if(opt == 3) cout << query(x, y) << '\n';
    }
    return 0;
}
```
时间复杂度显然单 $\operatorname{log}$。

LCT 维护动态双连通其实很经典。下面几道题也是这一类题型：

[P10657 本题的简化版](https://www.luogu.com.cn/problem/P10657)

[P2542 加边变成了删边](https://www.luogu.com.cn/problem/P2542)

[P5489 同时维护动态边双和点双，需要圆方树的知识](https://www.luogu.com.cn/problem/P5489)

完。
