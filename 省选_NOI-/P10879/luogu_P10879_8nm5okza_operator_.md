# P10879 「KDOI-07」对树链剖分的爱

[题目传送门](https://www.luogu.com.cn/problem/P10879)

## 题解

如果看到了 $1\le l_i\le r_i<i$ 应该是挺好做的（~~但是我怎么看不懂官方题解啊啊啊~~）。

因为每个点只会向前面连边，所以一个简单的想法就是从后往前考虑。我们在扫的过程中动态维护一下 $a_{i,j}$ 表示当前状态下 $i$ 到 $j$ 路径上期望加多少。具体来讲，我们每次找到当前点 $u$ 对应的所有路径 $(u,v)$，显然 $v$ 应当小于 $u$。然后对于所有 $(v,k)$，$l_u\le k\le r_u$，我们都要使 $a_{v,k}$ 加上 $\dfrac{a_{u,v}}{r_u-l_u+1}$（有等概率转移到任何一个状态），至此已经做到了 $O(n^3)$。

想要优化到 $O(n^2)$ 你只需要在扫的同时进行二维差分即可（两个一维差分也是可以等价替代的）。
 
代码（赛时我为了让自己想的更清楚，我代码里钦定只记录 $u\le v$ 的 $a_{u,v}$，导致有点繁琐）：

```cpp
//Date: 2024-08-15 13:12:20
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int rd() {
    int s=0,m=0;char ch=getchar();
    while(!isdigit(ch)) {if(ch=='-')m=1;ch=getchar();}
    while( isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
    return m?-s:s;
}
bool MBE;
namespace SOLVER {
const int M=998244353;
int qpow(int x,int y=M-2,int mod=M) {int s=1;for(;y;y>>=1,x=x*x%mod) if(y&1) s=s*x%mod;return s;}
int n,m,inv[5005],l[5005],r[5005],a[5005][5005],ans[5005];
void MAIN() {
    inv[1]=1;for(int i=2;i<=5000;i++) inv[i]=(M-M/i*inv[M%i]%M)%M;
    cin>>n;for(int i=2;i<=n;i++) l[i]=rd(),r[i]=rd();
    cin>>m;
    for(int i=1,u,v,w;i<=m;i++) {
        u=rd(),v=rd(),w=rd();
        if(u>v) swap(u,v);
        a[u][v]+=w,a[u-1][v]-=w,a[u][v-1]-=w,a[u-1][v-1]+=w;
    }
    for(int i=n;i>=2;i--) {
        for(int j=n;j>=1;j--) a[j][i]+=a[j+1][i]+a[j][i+1]-a[j+1][i+1]+M,a[j][i]%=M;
        for(int j=1;j<i;j++) {
            ans[i]+=a[j][i],ans[i]%=M;int ww=a[j][i]*inv[r[i]-l[i]+1]%M;
            if(l[i]<=j) {
                int R=min(j,r[i]);
                a[R][j]=(a[R][j]+ww)%M,a[R][j-1]=(a[R][j-1]-ww+M)%M;
                a[l[i]-1][j]=(a[l[i]-1][j]-ww+M)%M,a[l[i]-1][j-1]=(a[l[i]-1][j-1]+ww)%M;
            }
            if(r[i]>j) {
                int L=max(j+1,l[i]);
                a[j][r[i]]=(a[j][r[i]]+ww)%M,a[j-1][r[i]]=(a[j-1][r[i]]-ww+M)%M;
                a[j][L-1]=(a[j][L-1]-ww+M)%M,a[j-1][L-1]=(a[j-1][L-1]+ww)%M;
            }
        }
    }
    for(int i=2;i<=n;i++) cout<<ans[i]<<' ';
}
}
bool MED;
signed main() {
    //freopen(".in","r",stdin);freopen(".out","w",stdout);
    for(int tt=1;tt;tt--) SOLVER::MAIN();
    cerr<<(&MBE-&MED)/1024<<" B, "<<1000*clock()/CLOCKS_PER_SEC<<" ms\n";
    return 0;
}
```
