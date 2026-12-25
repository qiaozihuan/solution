# 题解

看到这个题最初的想法一定是考虑把贡献全部扔到叶子上，于是对于二三操作就可以直接线段树，但是一操作貌似是不能直接做的，它是一个子树加和若干单点加的形式，考虑如何将其贡献到叶子。假设对于一个点 $x$ 我们需要进行子树加 $y$，考虑其影响的是它子树中的所有叶子。设 $x$ 深度为 $\text{dep}_x$，对于一个叶子节点 $u_i$ 的深度为 $d$，那么 $x$ 对于 $u_i$ 的贡献就是 $(d-\text{dep}_x+1)\times y$，因为从叶子到子树根的链上每个点都要做贡献。我们可以借助原来线段树的形态，在当前点打标记处理。我们考虑拆开上述贡献，变成 $d\times y+(1-\text{dep}_x)\times y$，那么我们可以用两个标记分别维护两类贡献然后合起来即可。对于子树的单点加我们就直接在 $x$ 打一个加法标记即可。

于是这道题的本质就是一个线段树加法的板子然后维护了两种标记，修改操作我们可以按照上述方式操作，找修改区间的时候考虑借助线段树原来的形态，假设我们递归到当前点 $x$，如果还要递归，考虑左子树的最大节点编号与修改区间的大小关系即可。因为修改的编号是连续的，那么对应在线段树上的区间也会是连续的。查询就正常查即可。时间复杂度是 $\mathcal O(n\log n)$ 的。

# 代码

```cpp
int n, q, dfn[N << 2], len[N << 2], tr[N << 2], tg[N << 2][2], tim, dep[N << 2], sz[N << 2], sumd[N << 2];

#define ls x << 1
#define rs ls | 1
#define lson ls, l, mid
#define rson rs, mid + 1, r

inline void up(int x){sz[x] = sz[ls] + sz[rs] + 1; sumd[x] = sumd[ls] + sumd[rs];}
inline void pu(int x){tr[x] = Add(tr[ls], tr[rs]);}
inline void add(int x, int y1, int y2){
    ADD(tr[x], Add(Mul(len[x], y1), Mul(sumd[x], y2)));
    ADD(tg[x][0], y1); ADD(tg[x][1], y2);
}
inline void pd(int x){
    if(! tg[x][0] and ! tg[x][1])return;
    add(ls, tg[x][0], tg[x][1]);
    add(rs, tg[x][0], tg[x][1]);
    tg[x][0] = tg[x][1] = 0;
}
inline void bld(int x, int l, int r){
    dfn[x] = ++tim; len[x] = r - l + 1; dep[x] = dep[x >> 1] + 1;
    if(l == r)return sz[x] = 1, sumd[x] = dep[x], void();
    int mid = l + r >> 1; bld(lson); bld(rson); up(x);
}
inline void mdf(int x, int l, int r, int ql, int qr, int y, bool o){
    if(o){if(ql <= dfn[x] and dfn[x] <= qr)return add(x, y, 0);}
    else if(ql <= dfn[x]){
        if(dfn[x] + sz[x] - 1 <= qr)return add(x, Mul(Sub(1, dep[x]), y), y);
        if(dfn[x] <= qr)add(x, y, 0); if(l == r)return;
    }
    int mid = l + r >> 1; pd(x); if(ql < dfn[rs])mdf(lson, ql, qr, y, o);
    if(dfn[rs] <= qr)mdf(rson, ql, qr, y, o); pu(x);
}
inline int qry(int x, int l, int r, int ql, int qr){
    if(ql <= l and r <= qr)return tr[x]; int mid = l + r >> 1; pd(x);
    return Add(ql <= mid ? qry(lson, ql, qr) : 0, mid < qr ? qry(rson, ql, qr) : 0);
}

const string FileName = "tree";
signed main(){
    fileio(FileName);
    n = rd();
    for(int i = 2; i < n << 1; ++i)rd();
    q = rd(); bld(1, 1, n);
    for(int i = 1, o, l, r, x; i <= q; ++i){
        o = rd(); l = rd(), r = rd();
        if(o < 3)x = rd(), mdf(1, 1, n, l, r, x, o - 1);
        else wt(qry(1, 1, n, l, r)), pc('\n');
    }
    return 0;
}
```
