如果你通关铂金组了，那么你就没有**贝提拔**的机会了。

这道题可能用条件做比不用更难，反正我没有想到怎么使用这个条件。

本题相当于正数减去 $a_i$，非正数加上 $a_i$，求经过区间 $[l,r]$ 的操作后的值。

考虑整体使用平衡树维护，在 $l$ 处加入，$r$ 处查询，每次操作时分裂、修改、合并即可。

这里平衡树合并的复杂度似乎可以通过 $\log|a_i-a_{i+1}|$ 的势能分析出是 $O(n\log n\log V)$ 的，可能不难证明。

注意使用 Treap 维护时对于相等的值需要设置第二关键字进行比较，否则等值过多会退化。

时间为**均摊期望** $O(n\log n\log V)$，空间 $O(n)$：
```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=(1<<20)+100;
mt19937_64 rg(41719);
using ll=long long;
#define ls t[x][0]
#define rs t[x][1]
int n,m,a[N],b[N],rp[N];
vector<int>ad[N>>2],dl[N>>2];
int t[N][2],f[N],cnt,rt,ans[N];
ll v[N],tg[N],K;
void atg(int x,ll d){v[x]+=d,tg[x]+=d;}
void pd(int x){
    if(tg[x]){
        if(ls)atg(ls,tg[x]);
        if(rs)atg(rs,tg[x]);tg[x]=0;
    }
}
void pp(int x){f[ls]=f[rs]=x;}
void spt(int x,ll k,int &L,int &R){
    if(!x){L=R=0;return;}pd(x);
    if(v[x]<k)L=x,spt(rs,k,rs,R);
    else R=x,spt(ls,k,L,ls);pp(x);
}
int mg(int x,int y){
    if(!x||!y)return x|y;
    if(rp[x]<rp[y])swap(x,y);
    int L,R;spt(y,v[x],L,R),pd(x);
    ls=mg(ls,L),rs=mg(rs,R),pp(x);
    return x;
}
void ppd(int x){if(f[x])ppd(f[x]);pd(x);}
int main(){
    ios::sync_with_stdio(false),cin.tie(0);
    int i,j,k,l,r,x,y,z;
    for(x=1,cin>>n;x<=n;++x)cin>>a[x];
    for(i=1,cin>>m;i<=m;++i){
        cin>>l>>r>>b[i];rp[i]=i;
        ad[l].push_back(i);
        dl[r].push_back(i);
    }
    K=m+2,shuffle(rp+1,rp+m+1,rg);
    for(i=1;i<=n;++i){
        for(int p:ad[i]){
            v[p]=K*b[p]+p;
            rt=mg(rt,p);
        }
        spt(rt,K,l,r);
        atg(l,K*a[i]),atg(r,-K*a[i]);
        rt=mg(l,r),f[rt]=0;
        for(int p:dl[i])
            ppd(p),ans[p]=(v[p]-p)/K;
    }
    for(x=1;x<=m;++x)printf("%d\n",ans[x]);
    return 0;
}
```
