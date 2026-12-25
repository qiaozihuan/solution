一道非常好的容斥原理、矩阵题。建议难度：紫。

观察到只有 $4$ 种原料，需要全部买齐，因此可以进行容斥，所有方案先减去至少少 $1$ 种原料的方案，再加回至少少 $2$ 种原料的方案，以此类推。此过程可以使用二进制枚举哪些原料必须不选，这个状态记为 $ban$。（话说这是个老套路了。）去掉与 $ban$ 有交集的边。

> 如果两个二进制表示的集合 $s,t$ 有交集，则有 `s&t>0`（C++ 代码）。

对于这个去掉一些边的新图，计算有多少种方案，$k$ 步内能从起点 $1$ 绕回起点。如果是恰好 $k$ 步，这个问题相当简单：邻接矩阵 $k$ 次幂后 $(1,1)$ 的值。

本题求的是 $k$ 步内，需要一点转化。构造一个辅助结点编号为 $0$ 并构成自环，结点 $1$ 连向结点 $0$。这样转化过后，答案就是邻接矩阵 $k$ 次幂后 $(1,1)+(1,0)$，再 $-1$。$(1,1)$ 就是恰好 $k$ 步的答案，$(1,0)$ 是 $<k$ 步的答案，因为如果提前结束，就可以从 $1$ 走向 $0$，$0$ 构成自环也就继承了之前所有提前结束的方案。最后 $-1$ 是因为不能一上来就直接走向 $0$，相当于待在起点没有动。

```cpp
#include <bits/stdc++.h>
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define F first
#define S second
#define pii pair<ll, int>
#define ll long long
#define debug(x) cout<<#x<<":"<<x<<endl;
const int N=30, mod=5557;
using namespace std;

vector<pii> g[N];
map<char, int> mp;
int n, nn, m, t;
struct matrix
{
    int a[N+N][N+N]={0};
    matrix operator *(matrix b)
    {
        matrix c;
        rep(i, 0, nn) rep(j, 0, nn) rep(k, 0, nn)
            c.a[i][j]=(c.a[i][j]+a[i][k]*b.a[k][j]%mod)%mod;
        return c;
    }
};
matrix qp(matrix a, int b)
{
    matrix res;
    rep(i, 0, nn) res.a[i][i]=1;
    while(b)
    {
        if(b&1) res=res*a;
        a=a*a; b>>=1;
    }
    return res;
}
int calc(int ban)
{
    int a[N+N][N+N]={0};
    rep(u, 1, n)
    {
        for(pii t:g[u])
        {
            int v=t.F, w=t.S;
            a[u][v]=1;
            if(w&ban) continue; // 有交集
            a[u][u+n]=a[u+n][v]=1;
        }
    }
    a[1][0]=a[0][0]=1;
    matrix mat; memcpy(mat.a, a, sizeof a);
    mat=qp(mat, t);
    int res=(mat.a[1][1]+mat.a[1][0]-1+mod)%mod;
    return res;
}

int main()
{
    mp['J']=1; mp['B']=2; mp['M']=4; mp['P']=8;
    scanf("%d%d", &n, &m); nn=n+n;
    rep(i, 1, m)
    {
        int u, v; scanf("%d%d", &u, &v);
        string s; cin>>s;
        int st=0;
        for(char c:s) st+=mp[c];
        g[u].push_back({v, st});
    }
    scanf("%d", &t);
    int res=0;
    rep(msk, 0, 15)
    {
        int w=__builtin_popcount(msk);
        if(w&1) res=(res-calc(msk)+mod)%mod;
        else res=(res+calc(msk))%mod;
    }
    printf("%d", res);

    return 0;
}
```
