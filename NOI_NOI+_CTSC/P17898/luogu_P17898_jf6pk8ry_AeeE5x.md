## 前言

BSGS，是什么东西来着。离散对数又是啥。

## Solution

注意到 $n\le 200$，考虑用矩阵刻画每一轮的转移。

问题是操作并非常见的线性转移，而是连乘。

类比线性变换中的系数矩阵和向量，观察到乘等价于指数上的加，因此构造指数上的矩阵和向量，这样我们的操作就能变回线性变换。

其实就是状如取对数的东西。

---

考虑如果知道转移矩阵，怎么从 $A'$ 得到 $A$。转移矩阵 $M$ 固定一维存下标，另一维存贡献来源，值是系数，写成右乘形式：

$$
\left[\begin{matrix}
A'_1, A'_2, \cdots, A'_n
\end{matrix}\right]

\left[\begin{matrix}
M_{1, 1}, M_{1, 2}, \cdots, M_{1, n} \\
M_{2, 1}, M_{2, 2}, \cdots, M_{2, n} \\

\vdots\ \ \ \ \ \ \ddots\ \ \ \ \ \ \ \ \ \ \vdots\\

M_{n, 1}, M_{n, 2}, \ldots, M_{n, n}
\end{matrix}\right]

=

\left[\begin{matrix}
A_1, A_2, \cdots, A_n
\end{matrix}\right].
$$

说人话地：

$$
A'_{i} = \prod\limits_{j=1}^{n} A_j^{ M_{j, i}}.
$$

转移矩阵之间的合并就是简单的 $(+, \times )$ 矩阵乘法。

$$
M_{i, j} = \sum\limits_{k=1}^{n} T_{1, i, k} T_{2, k, j}.
$$

一次 $A_{x}\gets A_{u} A_{v}$ 的操作可以看作把 $M_{*, u}$ 和 $M_{*, v}$ 两列相加，直接覆盖到 $M_{*, x}$ 一列上。

需要注意指数矩阵的模数是 $998244352$ 而不是 $998244353$。以及注意是值就是 $0$ 还是只是模意义下恰好是 $0$ 的区别。

---

预处理所有 $M^{2^{i}}$，询问时，对 $k$ 二进制分解，合并所有转移矩阵，对 $A$ 进行变换即可得到一个复杂度爆炸的做法。

分析一下复杂度，预处理部分只需要合并两列，复制到新的一列上，还需要所有 $M^{2^i}$，显然是 $O(nm + n^3\log k)$。

单次查询需要 $\log k$ 次合并矩阵，每次合并 $O(n^3)$，最后应用给 $A$ 需要快速幂，总复杂度 $O(qn^3\log k+qn^2\log MOD)$。

显然过不去。

---

把 $\log k$ 次合并矩阵优化掉，我们注意到合并矩阵是 $O(n^3)$，而应用一个转移只有 $O(n^2\log MOD)$。

所以每次直接把对应次幂的矩阵应用到 $A$ 上，复杂度降为 $O(qn^2\log k\log MOD)$。

### Code

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static constexpr ulong long mod=998244353;
static inline ulong long qpow(ulong long x,ulong long a){
    ulong long res=1;
    while(a){if(a&1) (res*=x)%=mod;(x*=x)%=mod,a>>=1;}
    return res;
}

int n,m,q;

#define matrix vector<vector<pair<ulong long,bool> > >
static inline matrix matrix_empty(){return matrix(n,vector<pair<ulong long,bool> >(n,{0,true}));}

static inline matrix merge(matrix &t1,matrix &t2){
    matrix z=matrix_empty();
    for(int v=0;v<n;v++) for(int c=0;c<n;c++) for(int k=0;k<n;k++) if(!t2[c][k].second&&!t1[k][v].second){
        (z[c][v].first+=t2[c][k].first*t1[k][v].first)%=(mod-1);
        z[c][v].second=false;
    }return z;
}

#define Vector vector<ulong long>
static inline Vector Vector_empty(){return Vector(n);}

static inline void apply(Vector &x,matrix &t){
    Vector z=Vector_empty();
    for(int i=0;i<n;i++) z[i]=1;
    for(int i=0;i<n;i++) for(int c=0;c<n;c++) if(!t[c][i].second){
        if(!x[c]){z[i]=0;break;}
        (z[i]*=qpow(x[c],t[c][i].first))%=mod;
    }x.swap(z);
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>q;

    matrix trans=matrix_empty();
    for(int i=0;i<n;i++) trans[i][i]={1,false};
    for(int i=1;i<=m;i++){
        int x,u,v;cin>>x>>u>>v;x--,u--,v--;
        for(int c=0;c<n;c++){
            trans[c][x].first=(trans[c][u].first+trans[c][v].first)%(mod-1);
            trans[c][x].second=(trans[c][u].second&&trans[c][v].second);
        }
    }

    vector<matrix> t;
    t.push_back(trans);
    for(int i=1;i<20;i++) t.push_back(merge(t.back(),t.back()));

    while(q--){
        int k;cin>>k;
        Vector a=Vector_empty();
        for(int i=0;i<n;i++) cin>>a[i];

        while(k) apply(a,t[__lg(k&-k)]),k^=(k&-k);

        for(int i=0;i<n;i++) cout<<a[i]<<" ";
        cout<<"\n";
    }

    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0l/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::

卡不过去。

---

我们注意到预处理只有一只 $\log $ 而查询有两只 $\log $，十分不平衡。

因此我们考虑把二进制换成二十进制，这样预处理复杂度升到 $O(nm + 20\cdot n^3\log_{20} k)$，查询总复杂度降至 $O(qn^2\log_{20} k \log MOD)$。

$\log_{20} k<5$，所以预处理大概会从 $1.6\times 10^8$ 升到 $8\times 10^8$；查询从 $4.8\times 10^9$ 降到 $1.2\times 10^9$。

加一些剪枝，可能你不信这个能过，但这道题 TL 八秒，实际上最慢的也不到五秒。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static constexpr ulong long mod=998244353;
static inline ulong long qpow(ulong long x,ulong long a){
    ulong long res=1;
    while(a){if(a&1) (res*=x)%=mod;(x*=x)%=mod,a>>=1;}
    return res;
}

int n,m,q;

#define matrix vector<vector<pair<ulong long,bool> > >
static inline matrix matrix_empty(){return matrix(n,vector<pair<ulong long,bool> >(n,{0,true}));}

static inline matrix merge(matrix &t1,matrix &t2){
    matrix z=matrix_empty();
    for(int v=0;v<n;v++) for(int c=0;c<n;c++) for(int k=0;k<n;k++) if(!t2[c][k].second&&!t1[k][v].second){
        (z[c][v].first+=t2[c][k].first*t1[k][v].first)%=(mod-1);
        z[c][v].second=false;
    }return z;
}

#define Vector vector<ulong long>
static inline Vector Vector_empty(){return Vector(n);}

static inline void apply(Vector &x,matrix &t){
    Vector z=Vector_empty();
    for(int i=0;i<n;i++) z[i]=1;
    for(int i=0;i<n;i++) for(int c=0;c<n;c++) if(!t[c][i].second){
        if(!x[c]){z[i]=0;break;}
        (z[i]*=qpow(x[c],t[c][i].first))%=mod;
    }x.swap(z);
}

matrix t[5][21];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>q;

    matrix trans=matrix_empty();
    for(int i=0;i<n;i++) trans[i][i]={1,false};
    for(int i=1;i<=m;i++){
        int x,u,v;cin>>x>>u>>v;x--,u--,v--;
        for(int c=0;c<n;c++){
            trans[c][x].first=(trans[c][u].first+trans[c][v].first)%(mod-1);
            trans[c][x].second=(trans[c][u].second&&trans[c][v].second);
        }
    }

    for(int b=0;b<5;b++){
        t[b][0]=matrix_empty();
        for(int i=0;i<n;i++) t[b][0][i][i]={1,false};
        for(int i=1;i<=20;i++) t[b][i]=merge(t[b][i-1],(b?t[b-1][20]:trans));
    }
    
    while(q--){
        int k;cin>>k;
        Vector a=Vector_empty();
        for(int i=0;i<n;i++) cin>>a[i];

        for(int c=0;c<5;c++) apply(a,t[c][k%20]),k/=20;

        for(int i=0;i<n;i++) cout<<a[i]<<" ";
        cout<<"\n";
    }

    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0l/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
