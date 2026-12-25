这个问题严格弱于 [P11288 [COTS 2017] 模板 Z1](https://www.luogu.com.cn/problem/p11288)。直接考虑那个问题怎么做就可以了。

以下题解复制自 [我在 P11288 的题解](https://www.luogu.com.cn/article/8w9thj45)，代码来自 P11288，并非本题。

---

首先，$h=2$，即取值为 $0$ 或 $1$，是一个很值得思考的部分。考虑这个怎么做。

- 对于 $x_i=0$ 的询问，这整个区间肯定都是 $0$，直接把这些区间覆盖的位置去掉。
- 对于 $x_i=1$ 的询问，需要深思熟虑。

我们假设只有 $x_i=1$ 的询问，考虑 dp 来做。设 $dp_{i,j}$ 表示：只考虑前 $i$ 个位置的情况下，最后一个 $1$ 在位置 $j$ 的方案数。

转移是简单的，记录 $mx_i$ 表示：以 $i$ 为右端点的区间中，左端点的最大值（不存在区间则 $mx_i=-\inf$）。然后分类讨论：

- 如果 $i$ 填 $1$，那么对应的状态就是 $dp_{i,i}$，有 $dp_{i,i}=\sum\limits_{j<i}dp_{i-1,j}$。
- 如果 $i$ 填 $0$，那么先有 $dp_{i,j}=dp_{i-1,j}$（其中 $j<i$），然后把 $<mx_i$ 的所有 $j$ 对应的 $dp_{i,j}$ 全部赋值为 $0$。

容易发现，只需要维护区间乘、单点加、全局求和。可以使用双指针来优化这个过程，时间复杂度达到 $\Theta(n)$，当然用线段树也可以，只是复杂度是 $\Theta(n\log n)$ 的。

---

回到原题，考虑怎么把上面这个做法套到原题上去。

我们求出每个位置最大能填的数字，第 $i$ 个位置可以填数的最大值为 $lim_i$。这个是区间 $\operatorname{chkmin}$ 操作，序列并查集可以处理。

然后判断一下无解的情况，看每个询问是否合法，也就是对 $lim$ 数组求区间 $\max$，用 ST 表维护。

考虑一个询问内的哪些位置可以作为最大值。假设最大值是 $x$，那么只有 $lim_i=x$ 的位置 $i$ 可以作为最大值，因为这个区间内显然没有 $lim_i>x$ 的位置，$lim_i<x$ 的位置并不可能成为最大值。

考虑枚举一个值 $val$，然后把 $lim_i=val$ 的位置 $i$ 求出来，把 $<val$ 的值看作 $0$，把 $=val$ 的位置看作 $1$，你会发现这跟 $h=2$ 的部分分非常像，直接套就可以了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1e6+5,M=1e9+7;
int qpow(int x,int y){
    int s=x,rs=1;
    while (y){
        if (y&1)
            rs=rs*s%M;
        s=s*s%M,y>>=1;
    }
    return rs;
}
int n,m,c,V,lim[N],mp[N],ra[N],mxl[N],dp[N],rs=1;
struct node{
    int l,r,v;
    bool operator<(node x)const{
        return v<x.v;
    }
}a[N];
namespace dsu{
    int fa[N];
    int find(int x){
        if (fa[x]==x)
            return x;
        return fa[x]=find(fa[x]);
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if (x==y)
            return;
        fa[x]=y;
    }
}
using namespace dsu;
namespace ST{
    int lg[N],f[N][22];
    void build(){
        lg[0]=-1;
        fo(i,1,n){
            lg[i]=lg[i>>1]+1;
            f[i][0]=lim[i];
        }
        fo(j,1,20)
            fo(i,1,n-(1ll<<j)+1)
                f[i][j]=max(f[i][j-1],f[i+(1ll<<(j-1))][j-1]);
    }
    int query(int l,int r){
        int k=lg[r-l+1];
        return max(f[l][k],f[r-(1ll<<k)+1][k]);
    }
}
using namespace ST;
pii p[N];
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>V;
    fo(i,1,m){
        cin>>a[i].l>>a[i].r>>a[i].v;
        a[i].v++;
    }
    sort(a+1,a+m+1);
    fo(i,1,n+1)
        fa[i]=i,lim[i]=V;
    fo(i,1,m){
        int l=a[i].l,r=a[i].r,v=a[i].v;
        l=find(l);
        while (l<=r){
            lim[l]=v;
            merge(l,l+1);
            l=find(l);
        }
    }
    build();
    fo(i,1,m){
        int l=a[i].l,r=a[i].r,v=a[i].v;
        if (query(l,r)!=v){
            cout<<"0\n";
            return 0;
        }
    }
    fo(i,1,n){
        mp[i]=lim[i];
        p[i]={lim[i],i};
    }
    sort(mp+1,mp+n+1);
    c=unique(mp+1,mp+n+1)-mp-1;
    sort(p+1,p+n+1);
    int t=1,tq=1;
    fo(v,1,c){
        int L=t,R;
        while (t<=n&&p[t].fr==mp[v])
            t++;
        R=t-1;
        fo(i,L,R)
            ra[i-L+1]=p[i].sc;
        fo(i,1,R-L+1)
            mxl[i]=-1e18;
        while (tq<=m&&a[tq].v==mp[v]){
            int l=a[tq].l,r=a[tq].r;
            l=lower_bound(ra+1,ra+R-L+2,l)-ra;
            r=upper_bound(ra+1,ra+R-L+2,r)-ra-1;
            mxl[r]=max(mxl[r],l);
            tq++;
        }
        if (mp[v]==1)
            continue;
        int nn=R-L+1,sum=1,tag=1,lt=0;
        dp[0]=1;
        fo(i,1,nn){
            tag=tag*(mp[v]-1)%M;
            dp[i]=sum*qpow(tag,M-2)%M;
            sum=(sum*(mp[v]-1)%M+dp[i]*tag%M)%M;
            while (lt<mxl[i]){
                (sum+=M-dp[lt]*tag%M)%=M;
                lt++;
            }
        }
        rs=rs*sum%M;
    }
    cout<<rs<<'\n';
    return 0;
}
```
