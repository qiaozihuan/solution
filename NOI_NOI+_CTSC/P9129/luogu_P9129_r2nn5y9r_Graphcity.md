首先将整数区间 $[A,B]$ 差分为 $(A-1,\infty)-(B,\infty)$ 两部分计算答案。

如果一个数的位数 $> x$ 的位数，显然是大于 $x$ 本身的。这个可以直接组合数计算。重点考虑位数与 $x$ 相同的情况。

我们需要判断此时加数的操作是否合法。根据队头和队尾的插入方式，我们可以把这个串分成左右两个部分。我们用两个指针 $a,b$ 表示左半部分扫描到了 $A$ 的第 $a$ 位，右半部分扫描到了 $B$ 的第 $b$ 位。显然，如果这个数要 $> x$，就必须得满足一段前缀与 $x$ 相同，然后下一位大于 $x$ 的下一位。

设四个状态 $0\sim 3$ 依次表示：目前与 $x$ 相同；已经合法；暂未合法，左半部分最前面的数 $>x$；暂未合法，左半部分最前面的数 $\le x$。显然这四个状态能够囊括所有的情况。判定的过程就是直接模拟。

接下来的部分类似于 DP 套 DP。枚举左端点 $l$，设 $f_{i,j,k,l}$ 为到达位置 $i$，两个指针分别为 $j,k$，状态为 $l$ 的方案数。直接枚举下一个数填在左半还是右半部分，或者是不填就行了。

时间复杂度 $O(n^2k^2)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=300,Maxk=5e4,Mod=1e9+7;

int n,m,a[Maxn+5],ans[Maxk+5];
int C[Maxn+5][Maxn+5],pw[Maxn+5];
int f[Maxn+5][20][20][4],w[20],s;
vector<pair<int,int>> v[Maxn+5];

inline void Init()
{
    C[0][0]=pw[0]=1; For(i,1,Maxn) pw[i]=2*pw[i-1]%Mod;
    For(i,1,Maxn) {C[i][0]=1; For(j,1,i) C[i][j]=(C[i-1][j]+C[i-1][j-1])%Mod;}
}
inline void Get(ll x)
{
    while(x) w[++s]=x%10,x/=10;
    reverse(w+1,w+s+1);
}
inline void add(int &x,int y) {x=(x+y)%Mod;}
inline void Solve(ll K,int tp)
{
    s=0,Get(K);
    For(l,1,n)
    {
        memset(f,0,sizeof(f));
        For(i,0,s) f[l-1][i][i+1][0]=f[l-1][i][i+1][3]=1;
        For(i,l,n)
        {
            memcpy(f[i],f[i-1],sizeof(f[i-1]));
            For(x,0,s) For(y,x+1,s+1)
            {
                if(x)
                {
                    if(a[i]<=w[x]) add(f[i][x-1][y][3],f[i-1][x][y][2]),
                                   add(f[i][x-1][y][3],f[i-1][x][y][3]);
                    if(a[i]==w[x]) add(f[i][x-1][y][1],f[i-1][x][y][2]),
                                   add(f[i][x-1][y][1],f[i-1][x][y][1]),
                                   add(f[i][x-1][y][0],f[i-1][x][y][0]);
                    if(a[i]>w[x])  add(f[i][x-1][y][2],f[i-1][x][y][2]),
                                   add(f[i][x-1][y][2],f[i-1][x][y][3]);
                }
                if(y<=s)
                {
                    add(f[i][x][y+1][2],f[i-1][x][y][2]);
                    add(f[i][x][y+1][3],f[i-1][x][y][3]);
                    add(f[i][x][y+1][1],f[i-1][x][y][1]);
                    if(a[i]==w[y]) add(f[i][x][y+1][0],f[i-1][x][y][0]);
                    if(a[i]>w[y])  add(f[i][x][y+1][1],f[i-1][x][y][0]);
                }
            }
        }
        for(auto [r,id]:v[l])
        {
            int res=(1ll*f[r][0][s+1][0]+f[r][0][s+1][1]+f[r][0][s+1][2])%Mod;
            For(i,s+1,r-l+1) res=(res+1ll*C[r-l+1][i]*pw[i])%Mod;
            ans[id]=(ans[id]+1ll*tp*res)%Mod;
        }
    }
}

int main()
{
    ll A,B; cin>>n>>A>>B; Init();
    For(i,1,n) cin>>a[i];
    cin>>m;
    For(i,1,m) {int l,r; cin>>l>>r; v[l].emplace_back(r,i);}
    Solve(A,1),Solve(B+1,Mod-1);
    For(i,1,m) cout<<ans[i]<<endl;
    return 0;
}
```
