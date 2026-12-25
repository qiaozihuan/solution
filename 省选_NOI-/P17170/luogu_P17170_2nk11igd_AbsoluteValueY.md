首先先把题意建模清楚：我们可以对任意整行、整列做全局异或操作，第 $$i$$ 行只能选不超过 $$R_i$$ 的数异或，第 $$j$$ 列只能选不超过 $$C_j$$ 的数异或。我们需要用最少的行、列操作拼出给定矩阵，无解输出 $$-1$$。

设第$$i$$ 行最终异或的值为 $$a_i$$，第 $$j$$ 列最终异或的值为 $$b_j$$。显然矩阵每一格满足 $$A_{i,j}=a_i\oplus b_j$$，整张矩阵完全由行值和列值的异或关系决定。

接下来可以推出矩阵合法的必要条件：$$A_{i,j}=A_{i,1}\oplus A_{1,j}\oplus A_{1,1}$$。只要有任意一个位置不满足该式，就不存在合法的 $$a_i,b_j$$，直接无解。

合法矩阵可以进一步化简变量。我们设未知数 $$x=r_0[0]$$（第一行第一列的基准值），那么所有行、列的异或值都可以用 $$x$$ 唯一表示：$$a_i=c0[i]\oplus x,\ b_j=r0[j]$$。也就是说，$$x$$整张题的合法解只由一个变量  决定。

我们的目标是最小化操作次数，换个更好做的思路：操作越少，代表能不操作的行和列越多。某一行可以不操作的充要条件是：该行对应的 $$a_i\le R_i$$；某一列可以不操作的充要条件是：该列对应的 $$b_j\le C_j$$。于是问题转化为：找到合法的 $$x$$，最大化可免操作的行、列总数。

直接暴力枚举 $$x$$ 显然不现实，我们需要挖掘二进制约束性质来缩小区间。对每个行、列的限制值域，我们可以求出它的有效二进制位数 $$k$$，这个位数决定了 $$x$$ 高位的固定约束。

对于每一个二进制高位，所有行、列给出的约束必须统一。如果同一个高位出现互相矛盾的取值，说明不存在任何合法 $$x$$，直接无解。

在所有合法高位约束确定后，我们能得到一个固定高位 $$fx$$，同时求出最小合法位数 $$k_{min}$$。不难发现，$$x$$ 的低位 $$k_{min}$$ 位可以任意取，因此所有合法 $$x$$ 一定落在连续区间 $$[fx,fx+2^{k_{min}}-1]$$。我们只需要在这一段区间内找最优解即可。

接下来考虑统计合法贡献。对每一行，满足 $$a_i\oplus x\le R_i$$ 的 $$x$$ 是一段或多段区间；每一列同理。我们可以写一个区间拆分函数，把每个行、列的合法 $$x$$ 区间转成差分事件。

随后用扫描线差分统计全局贡献。把所有区间的加减事件排序，在合法 $$x$$ 区间内扫描，实时维护当前可免操作的总数，记录全局最大值 $$mx$$。

最后答案就很直观了：总操作数为总行列数减去最多能省下的操作数，即 $$ans=2(n+m)-mx$$。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
typedef long long ll;
const int MB=30;
void add(int a,int R,vector<pair<ll,int>>&e){
    if(R<0)return;
    if(R==0){
        ll p=a;
        e.emplace_back(p,1);
        e.emplace_back(p+1,-1);
        return;
    }
    ll pre=0;
    bool tg=1;
    for(int bt=MB;bt>=0;--bt){
        if(!tg){
            ll l=pre;
            ll r=pre|((1LL<<(bt+1))-1);
            e.emplace_back(l,1);
            e.emplace_back(r+1,-1);
            return;
        }
        int rb=(R>>bt)&1;
        int ab=(a>>bt)&1;
        if(rb==1){
            int xb=ab^0;
            ll l=pre|((ll)xb<<bt);
            ll r=l|((1LL<<bt)-1);
            e.emplace_back(l,1);
            e.emplace_back(r+1,-1);
            pre|=((ab^1)<<bt);
        }else pre|=(ab<<bt);
    }
    ll p=pre;
    e.emplace_back(p,1);
    e.emplace_back(p+1,-1);
}
int main(){
    ios::sync_with_stdio(false);cin.tie(nullptr);
    int T;cin>>T;
    while(T--){
        int n,m;cin>>n>>m;
        vector<int> R(n),C(m);
        for(int i=0;i<n;++i)cin>>R[i];
        for(int j=0;j<m;++j)cin>>C[j];
        vector<int> r0(m),c0(n);
        bool ok=1;
        for(int j=0;j<m;++j)cin>>r0[j];
        c0[0]=r0[0];
        for(int i=1;i<n;++i){
            cin>>c0[i];
            for(int j=1;j<m;++j){
                int v;cin>>v;
                if(ok){
                    int exp=c0[i]^r0[j]^r0[0];
                    if(exp!=v)ok=0;
                }
            }
        }
        if(!ok){cout<<"-1\n";continue;}
        vector<int> a(n),b(m);
        int a00=r0[0];
        for(int i=0;i<n;++i)a[i]=c0[i]^a00;
        for(int j=0;j<m;++j)b[j]=r0[j];
        vector<int> bv(MB+1,-1);
        bool fl=0;
        int kmin=MB+1;
        auto ac=[&](int val,int k){
            if(k<kmin)kmin=k;
            for(int p=k;p<=MB;++p){
                int bt=(val>>p)&1;
                if(bv[p]==-1)bv[p]=bt;
                else if(bv[p]!=bt)fl=1;
            }
        };
        for(int i=0;i<n;++i){
            int k=R[i]==0?0:(31-__builtin_clz(R[i]))+1;
            ac(a[i],k);
        }
        for(int j=0;j<m;++j){
            int k=C[j]==0?0:(31-__builtin_clz(C[j]))+1;
            ac(b[j],k);
        }
        if(fl){cout<<"-1\n";continue;}
        ll fx=0;
        for(int p=0;p<=MB;++p)if(bv[p]==1)fx|=1LL<<p;
        ll xl=fx,xr=fx+((1LL<<kmin)-1);
        vector<pair<ll,int>> e;
        e.reserve(60*(n+m)+2*(n+m));
        for(int i=0;i<n;++i)add(a[i],R[i],e);
        for(int j=0;j<m;++j)add(b[j],C[j],e);
        for(int i=0;i<n;++i){
            ll p=a[i];
            e.emplace_back(p,1);
            e.emplace_back(p+1,-1);
        }
        for(int j=0;j<m;++j){
            ll p=b[j];
            e.emplace_back(p,1);
            e.emplace_back(p+1,-1);
        }
        sort(e.begin(),e.end());
        ll cur=0,mx=0,pp=0;
        for(auto&pr:e){
            ll pos=pr.first;
            int d=pr.second;
            ll l=max(pp,xl);
            ll r=min(pos-1,xr);
            if(l<=r&&cur>mx)mx=cur;
            cur+=d;
            pp=pos;
        }
        ll l=max(pp,xl);
        ll r=xr;
        if(l<=r&&cur>mx)mx=cur;
        ll ans=2LL*(n+m)-mx;
        cout<<ans<<'\n';
    }
    return 0;
}
```
