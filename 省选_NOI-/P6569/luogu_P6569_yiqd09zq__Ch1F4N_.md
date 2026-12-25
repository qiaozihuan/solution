首先需要观察到的事情是，无论哪一天，哪个城市，其魔法值都是若干城市初始魔法值异或的结果。

所以设计状态 $g_{i,j,k}$ 表示第 $k$ 天，城市 $i$ 的魔法值的异或中是否有城市 $j$ 的初始魔法值。由于第三维太大，我们去掉第三维，转而将 $g$ 描述的时间跨度称为一个过程。

然后假设考虑在两个过程，第 $1 \sim k_1$ 天，与第 $k_1 \sim k_2$ 天的转移中，假若知道两个过程分别的 $g_1,g_2$ 值，能否求出这两个过程前后拼接后的 $g_3$ 值。

手推一下不难得出有 ${g_3}_{i,j} = \oplus_{1 \leq k \leq n} {g_1}_{i,k} \And {g_2}_{k,j}$。

再手玩一下或者可以直接猜出来这个矩阵运算具有结合律，于是考虑矩阵快速幂，转移矩阵实际上就是邻接矩阵，但是朴素地做是 $O(q \times n^3 \log a)$，难以接受。

于是考虑修改一下状态，$g_{i,j}$ 表示城市 $i$ 的魔法值因为城市 $j$ 的贡献要异或上多少，那么最开始的 $f$ 可以作为一个 $1 \times n$ 的向量，而转移矩阵的每个位置权值也从 $1$ 改变为全集，这样修改后，我们发现将向量乘上天数对应的转移矩阵后得到的新向量就是每个城市在对应天数后的魔法值！

剩下的就简单了，考虑倍增预处理出转移矩阵的 $2^i$ 次幂，由于矩阵乘向量是 $O(n^2)$ 的，于是复杂度被优化到 $O(n^3 \log a + q \times n^2 \log a)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn = 114;
int n,m,q;
struct Matrix{
    int a[maxn][maxn],n,m;
    Matrix(int N=0,int M=0){
        n=N,m=M;
        for(int i=1;i<=n;i++)
            for(int j=1;j<=m;j++) a[i][j]=0;
        return ;
    }
    Matrix operator*(const Matrix& x)const{
        Matrix res=Matrix(n,x.m);
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                for(int k=1;k<=x.m;k++) res.a[i][k]^=(a[i][j]&x.a[j][k]);
            }
        }
        return res;
    }
}e,base[32];
const int U = (1ll<<32)-1;
int f[maxn];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++) cin>>f[i];
    e=Matrix(1,n),base[0]=Matrix(n,n);
    for(int i=1;i<=n;i++) e.a[1][i]=f[i];
    for(int i=1;i<=m;i++){
        int u,v;
        cin>>u>>v;
        base[0].a[u][v]=base[0].a[v][u]=U;
    }
    for(int i=1;i<32;i++) base[i]=base[i-1]*base[i-1];
    while(q--){
        int x;
        cin>>x;
        Matrix res=e;
        for(int i=0;i<32;i++){
            if((1ll<<i)&x) res=res*base[i];
        }
        cout<<res.a[1][1]<<'\n';
    }
    return 0;
}
```

为什么异或与运算会有结合律？

拆位考虑，你发现当只有 $0,1$ 时这相当于模 $2$ 意义下的加乘运算。
