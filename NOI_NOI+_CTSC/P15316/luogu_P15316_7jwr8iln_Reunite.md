直接用原来的式子算显然不行，考虑拆贡献。想到一个经典 trick：按照值从小到大一层一层填。就是考虑对值域从小到大扫描线，从 $v$ 到 $v+1$ 的时候把所有 $a_i\ge v+1$ 的位置全部 $+1$。显然我们计入贡献的时候会取极长 $+1$ 区间，否则白白浪费横跨两个相邻区间的 $w$。

转化为，所有区间 $[L,R]$ 有一个权值 $v_{L,R}=\sum_{L\le l \le r \le R} w_{l,r}$ 和代价 $c_{L,R}=R-L+1$，那么原问题转化为完全背包。

有一个小问题，我们从小到大填的过程中，所有 $+1$ 的区间应仅存在包含和相离两种关系，而直接背包没有考虑这个限制，那真对吗？画一下区间相交的和包含的情况，发现满足四边形不等式，那就不用管了最优化决策的时候自动不可能非法。

注意到代价种类只有 $n$ 种，显然可以把简化一下，问题是背包怎么跑。发现代价最大只有 $n=50$，而容量达到 $10^9$，我们发动人类智慧，直接取性价比最大的那个，最后剩下 $2000$ 容量再跑完全背包就可以了。其实就是对的，好像有结论是这种情况留 $\frac{n^2}{2}$ 就足以算出最优解。

总复杂度 $O(Tn^3)$，目前最优解。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define int long long
using namespace std;

int T,n,V;
int u[55];
int f[1305];
int w[55][55];
int v[55][55];

inline void in(int &n){
    n=0;
    char c=getchar();
    while(c<'0' || c>'9') c=getchar();
    while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
    return ;
}

signed main(){
    in(T);
    while(T--){
        in(n),in(V);
        for(int i=1;i<=n;i++)
            for(int j=i;j<=n;j++) in(w[i][j]);
        for(int i=1;i<=n;i++) u[i]=0;
        for(int i=1;i<=n;i++) u[1]=max(u[1],w[i][i]),v[i][i]=w[i][i];
        for(int d=2;d<=n;d++){
            for(int i=1;i+d-1<=n;i++){
                int j=i+d-1;
                v[i][j]=w[i][j]+v[i+1][j]+v[i][j-1]-v[i+1][j-1];
                u[d]=max(u[d],v[i][j]);
            }
        }
        double mx=0;
        int cc,ww;
        for(int i=1;i<=n;i++) if(mx<1.0*u[i]/i) mx=1.0*u[i]/i,cc=i,ww=u[i];
        int VV=min(1250ll,V);
        V-=VV;
        int x=V/cc,S=x*ww;
        VV+=V-x*cc;
        memset(f,0,sizeof(f));
        for(int i=1;i<=n;i++){
            for(int j=i;j<=VV;j++)
                f[j]=max(f[j],f[j-i]+u[i]);
        }
        printf("%lld\n",f[VV]+S);
    }

    return 0;
}
```
