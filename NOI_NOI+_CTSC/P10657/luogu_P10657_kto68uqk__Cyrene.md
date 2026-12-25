是一道 **LCT 维护动态边双**的好题。使用 LCT + 并查集实现。

思路比较简单：当每次添加一条新边时，判断新边所连接的两个端点是否已经连通。如果已经连通，说明当前出现了新的边双，然后将这个新的边双缩成一个点即可。

那么缩点应该怎么缩呢？假设新边连接的两个端点在并查集上的父亲分别是 $x$ 和 $y$（注意是在**并查集**上的父亲）。我们通过 LCT 基本操作之 `split` 提取出 $x$ 和 $y$，此时假设是把 $y$ 转到了根，显然 $x$ 到 $y$ 的路径，也就是现在 $y$ 的子树上的点就是新边双上的点。那么进行一次 `dfs` 找出 **$y$ 的子树上的点**，将这些点**在并查集上的父亲**全部指向 $y$ 并**断开它们的左右儿子**即可。

然后说一下信息合并。由于题目要我们查找的是每个边双的节点数，因此在维护并查集的时候。我们需要同步**更新一个 $siz$ 数组**来存储每个节点的子树大小，缩点时将被缩到的点的 $siz$ 更新进缩到的点的 $siz$，最后返回缩到的点的 $siz$ 就是答案。

最后警示一下后人：在完成一次缩点后，被缩掉的节点就相当于废弃不再使用了（因为只有单向加边操作，所以最后没有被缩掉的点数一定单调不增）。这个时候真正有效的节点就应该是它在并查集上的父亲。那么在进行 LCT 信息合并的时候，查找的父节点不应该是 LCT 上的父节点，而是 **LCT 上的父节点在并查集上的父节点**。因此进行 `access`，`splay` 等操作时要注意一下（~~就是这个可恶的东西硬控了我半天啊啊啊~~）。

代码（连 `pushup` 都不用写，是不是很简单）：
```cpp
#include<bits/stdc++.h>
#define LoveCyrene ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
using namespace std;
constexpr int N = 2e5 + 7891;

struct LinkCut{
    int fa, son[2], rev;
    #define fa(x) LCT[x].fa
    #define lson(x) LCT[x].son[0]
    #define rson(x) LCT[x].son[1]
    #define rev(x) LCT[x].rev
} LCT[N];

int UFS[N], siz[N];

void init(int x) { iota(UFS, UFS + x + 1, 0), fill(siz + 1, siz + x + 1, 1); }

int find(int x) { return x == UFS[x] ? x : UFS[x] = find(UFS[x]); }

int fat(int x){ return find(fa(x)); }

bool isroot(int x){
    int f = fat(x);
    return !f || (lson(f) != x && rson(f) != x);
}

void pushdown(int x){
    if (rev(x)){
        swap(lson(x), rson(x));
        rev(lson(x)) ^= 1;
        rev(rson(x)) ^= 1;
        rev(x) = 0;
    }
}

void rotate(int x){
    int y = fat(x), z = fat(y);
    int k = (rson(y) == x);
    if (!isroot(y)) LCT[z].son[rson(z) == y] = x;
    fa(x) = z;
    fa(y) = x;
    LCT[y].son[k] = LCT[x].son[k ^ 1];
    if (LCT[x].son[k ^ 1]) fa(LCT[x].son[k ^ 1]) = y;
    LCT[x].son[k ^ 1] = y;
}

void splay(int x){
    static int Skirk[N];
    int y = x, top = 0;
    Skirk[++top] = y;
    while (!isroot(y)) Skirk[++top] = y = fat(y);
    while (top) pushdown(Skirk[top--]);
    while (!isroot(x)){
        y = fat(x);
        int z = fat(y);
        if (!isroot(y)) rotate(((rson(z) == y) ^ (rson(y) == x)) ? x : y);
        rotate(x);
    }
}

void access(int x) { for (int y = 0; x; y = x, x = fat(x)) splay(x), rson(x) = y; }

void makeroot(int x){
    x = find(x);
    access(x); splay(x); rev(x) xor_eq 1;
}

int findroot(int x){
    x = find(x);
    access(x); splay(x);
    pushdown(x);
    while (lson(x)) pushdown(x), x = lson(x);
    splay(x);
    return x;
}

void split(int x, int y){ makeroot(x), access(y), splay(y); }

void merge(int x, int y){
    vector<int> nodes;
    x = find(x), y = find(y);
    split(x, y);
    function<void(int)> dfs = [&](int u){
        if (!u) return;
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
            siz[rep] += siz[v];
            lson(v) = rson(v) = 0;
            fa(v) = rep;
        }
    }
    lson(rep) = rson(rep) = 0;
    rev(rep) = 0;
}

int link(int x, int y){ 
    x = find(x), y = find(y);
    if (x == y) return siz[x];
    if (findroot(x) != findroot(y)){
        makeroot(x);
        fa(x) = y;
        return -1;
    }
    else{
        merge(x, y);
        return siz[find(x)];
    }
}

signed main(){
    LoveCyrene;
    int n, m, p;
    cin >> n >> m >> p;
    init(n);
    for (int i = 1; i <= m; ++i){
        int u, v; cin >> u >> v;
        link(u, v);
    }
    for (int i = 1; i <= p; ++i){
        int u, v; cin >> u >> v;
        int res = link(u, v);
        if (res == -1) cout << "No\n";
        else cout << res << '\n';
    }
    return 0;
}
```
复杂度显然 $O((n+m+p) \operatorname{log}n)$。
