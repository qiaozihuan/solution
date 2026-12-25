# P9613 题解

ABC 又又又出原题了。

## 思路

可以说 P3193 是这道题的弱化版，我们回顾一下在 P3193 我们是怎么做的。

P3193 只有一个串，我们对这个串建立 KMP 的失配指针，假设当前已经匹配到了第 $i$ 个位置，添加了新的字符 $c$ 之后，来到了 $j$ 这个位置，那么我们不妨从 $i$ 这个点向 $j$ 连一条有向边，表示 dp 的过程中 $i$ 这个点的方案数可以传递到 $j$，最后用矩阵快速幂来加速这个过程。

现在回到这道题中，给定了若干个串，那么我们可以对这些串建立 Trie 树，在这棵 Trie 树上跑 KMP，也就是建立了 AC 自动机，连边方式与上述同理，一旦匹配到某个节点作为某个串的最后一个字符，那么我们就不再向后转移，依旧使用矩阵快速幂加速这个过程。

## 代码

```cpp
int n,k,m;
int tr[N][M],idx;
int ne[N];
bool flag[N];
string s;

struct Matrix {
    int n,m;
    int mat[N][N];
    int* operator [] (i32 i) {
        return mat[i];
    }
    inline friend Matrix operator * (Matrix a,Matrix b) {
        int n,m,p;
        n=a.n,m=a.m,p=b.m;
        Matrix mat;
        mat.n=n,mat.m=p;
        _rep(i,1,n) _rep(j,1,p) _rep(k,1,m) (mat[i][j]+=a[i][k]*b[k][j])%=mod;
        return mat;
    }
} G,B;

inline void insert() {
    int u=0;
    _for(i,s) {
        int c=i-'a';
        if (!tr[u][c]) tr[u][c]=++idx;
        u=tr[u][c];
    }
    flag[u]=true;
}

inline void build() {
    queue<int> q;
    _rep(c,0,25) if (tr[0][c]) q.emplace(tr[0][c]);
    while (!q.empty()) {
        int u=q.front(); q.pop();
        if (flag[ne[u]]) flag[u]=true;
        _rep(c,0,25) {
            if (!tr[u][c]) tr[u][c]=tr[ne[u]][c];
            else ne[tr[u][c]]=tr[ne[u]][c],q.emplace(tr[u][c]);
        }
    }
}

inline Matrix ksm(Matrix a,int b) {
    if (b==1) return a;
    auto k=ksm(a,b>>1);
    if (b&1) return k*k*a;
    else return k*k;
}

i32 main() {
    read(n,k);
    _rep(i,1,k) {
        read(m);
        readstr(s);
        insert();
    }
    build();
    G.n=G.m=idx+1;
    B.n=1,B.m=idx+1;
    B[1][1]=1;
    _rep(u,0,idx) {
        if (flag[u]) continue;
        _rep(c,0,25) {
            int v=tr[u][c];
            if (flag[v]) continue;
            int fr=u+1,to=v+1;
            G[fr][to]++;
        }
    }
    G=ksm(G,n);
    B=B*G;
    int ans=0;
    _rep(i,0,idx) if (!flag[i]) (ans+=B[1][i+1])%=mod;
    write(ans);
    return 0;
}
```
