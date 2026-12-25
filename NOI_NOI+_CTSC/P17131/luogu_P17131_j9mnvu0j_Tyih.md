# Solution

题目要求的是前缀 $\min,\max$ 的乘积的和。

可以考虑如何合并两个区间得到答案。

对于左边区间，会向右边区间贡献整个区间的 $\min,\max$，思考这会对答案造成什么影响。

对 $\min,\max$ 分别考虑影响，设 $mnn,mxx$ 表示左区间的 $\min,\max$。

可以求出 $p_1$ 表示右边区间最远满足前缀 $\min$ 大于等于 $mnn$ 的位置，和 $p_2$ 表示右边区间最远满足前缀 $\max$ 小于等于 $mxx$ 的位置，可以二分求出。

那么这部分的区间会全部被赋值成 $mnn$ 和 $mxx$。

考虑对答案的影响。

先进行分类讨论，若 $p_1<p_2$ 那么有 $[1,p_1]$ 的所有前缀 $\min,\max$ 就是 $mxx,mnn$。

对于区间 $[p_1+1,p_2]$ 的前缀 $\min$ 不会变化，而前缀 $\max$ 会变为 $mxx$，只需要维护这个区间的前缀 $\min$ 的和就可以计算贡献。

对于区间剩余的部分不会有任何改变，维护一下答案的前缀和做一下差分就好了。

对于 $p_1\ge p_2$ 也是同理，只需要维护一下区间的前缀 $\max$ 的前缀和就好了。（好拗口。。。）

对于区间加和区间赋值打个 tag 就好了，重构复杂度线性。

可以用单侧递归线段树或分块维护，感觉分块好写一点就写了分块。

设块长是 $B$，认为 $n,q$ 同阶，那么复杂度为 $\mathcal{O}(\frac{n^2\log n}{B}+nB)$，取 $B=\sqrt{n\log n}$ 复杂度最优。但由于二分常数小，实测 $B=500$ 左右跑的最快。

# Code

```cpp
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define ull unsigned ll
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=2e5+20,B=500,M=B+20,P=N/B+20;
const ll INF=1ll<<60,mod=1e9+7; 
namespace H_H{
    int n,m,a[N];
    int id[N],bg[P],ed[P];
    int mn[P][M],mx[P][M];
    unsigned ll sum[P][M],smn[P][M],smx[P][M];
    int add[P],cov[P];
    inline void build(int t){//重构
        mn[t][1]=mx[t][1]=a[bg[t]];
        sum[t][1]=1ll*mn[t][1]*mx[t][1];
        smn[t][1]=mn[t][1];smx[t][1]=mx[t][1];
        for(int i=bg[t]+1;i<=ed[t];i++){
            int pos=i-bg[t]+1;
            mn[t][pos]=min(mn[t][pos-1],a[i]);
            mx[t][pos]=max(mx[t][pos-1],a[i]);
            smn[t][pos]=smn[t][pos-1]+mn[t][pos];
            smx[t][pos]=smx[t][pos-1]+mx[t][pos];
            sum[t][pos]=sum[t][pos-1]+1ll*mn[t][pos]*mx[t][pos];
        }
    }
    inline void down(int t){//下传标记
        for(int i=bg[t];i<=ed[t];i++){
            if(cov[t]!=-1) a[i]=cov[t];
            a[i]+=add[t];
        }
        add[t]=0,cov[t]=-1;
        build(t);
    }    
    inline void update1(int l,int r,int v){//区间加
        int ld=id[l],rd=id[r];
        if(ld==rd){
            down(ld);
            for(int i=l;i<=r;i++) a[i]+=v;
            build(ld);
            return ;
        }
        down(ld);down(rd);
        for(int i=l;i<=ed[ld];i++) a[i]+=v;
        for(int i=bg[rd];i<=r;i++) a[i]+=v;
        build(ld);build(rd);
        for(int i=ld+1;i<rd;i++) add[i]+=v;
    }
    inline void update2(int l,int r,int v){//区间赋值
        int ld=id[l],rd=id[r];
        if(ld==rd){
            down(ld);
            for(int i=l;i<=r;i++) a[i]=v;
            build(ld);
            return ;
        }
        down(ld);down(rd);
        for(int i=l;i<=ed[ld];i++) a[i]=v;
        for(int i=bg[rd];i<=r;i++) a[i]=v;
        build(ld);build(rd);
        for(int i=ld+1;i<rd;i++) cov[i]=v,add[i]=0;        
    }
    inline ull get1(int &mxx,int &mnn,int l,int r){//散块暴力求
        ull ans=0;
        for(int i=l;i<=r;i++){
            mxx=max(mxx,a[i]);mnn=min(mnn,a[i]);
            ans+=1ll*mxx*mnn;
        }
        return ans;
    }
    inline ull get2(int &mxx,int &mnn,int t){//整块
        int len=ed[t]-bg[t]+1;
        if(cov[t]!=-1){
            mxx=max(mxx,cov[t]+add[t]);
            mnn=min(mnn,cov[t]+add[t]);
            return (ull)len*mxx*mnn;
        }
        ull ans=0;
        int p1=upper_bound(mn[t]+1,mn[t]+1+len,mnn-add[t],greater<int>())-mn[t]-1;
        int p2=upper_bound(mx[t]+1,mx[t]+1+len,mxx-add[t])-mx[t]-1;
        if(p1<p2){
            ans=(ull)p1*mxx*mnn;
            ans+=(ull)mxx*(smn[t][p2]-smn[t][p1]+(ull)(p2-p1)*add[t]);
            ans+=sum[t][len]-sum[t][p2];
            ans+=(ull)add[t]*(smx[t][len]-smx[t][p2]+smn[t][len]-smn[t][p2]);
            ans+=(ull)add[t]*add[t]*(len-p2);
        }
        else{
            ans=(ull)p2*mxx*mnn;
            ans+=(ull)mnn*(smx[t][p1]-smx[t][p2]+(ull)(p1-p2)*add[t]);
            ans+=sum[t][len]-sum[t][p1];
            ans+=(ull)add[t]*(smx[t][len]-smx[t][p1]+smn[t][len]-smn[t][p1]);
            ans+=(ull)add[t]*add[t]*(len-p1);            
        }
        mxx=max(mxx,mx[t][len]+add[t]);
        mnn=min(mnn,mn[t][len]+add[t]);
        return ans;
    }
    inline ull query(int l,int r){//查询
        int ld=id[l],rd=id[r];
        if(ld==rd){
            int mxx=0,mnn=mod;
            down(ld);
            return get1(mxx,mnn,l,r);
        }
        int mxx=0,mnn=mod;
        ull ans=0;
        down(ld);down(rd);
        ans+=get1(mxx,mnn,l,ed[ld]);
        for(int i=ld+1;i<rd;i++) ans+=get2(mxx,mnn,i);
        ans+=get1(mxx,mnn,bg[rd],r);
        return ans;
    }
    int main(){
        cin>>n>>m;
        MS(cov,-1);
        for(int i=1;i<=n;i++) cin>>a[i];
        for(int i=1;i<=n;i++){
            id[i]=i/B+1;
            if(!bg[id[i]]) bg[id[i]]=i;
            ed[id[i]]=i;
        }
        int tot=id[n];
        for(int t=1;t<=tot;t++) build(t);
        for(int i=1,op,l,r,v;i<=m;i++){
            cin>>op>>l>>r;
            if(op==1){
                cin>>v;
                update1(l,r,v);
            }
            if(op==2){
                cin>>v;
                update2(l,r,v);
            }
            if(op==3){
                cout<<query(l,r)<<"\n";
            }
        }
        return 0;
    }
}
int main(){ 
    freopen("1.in","r",stdin);
    freopen("1.out","w",stdout);
    IOS;H_H::main();
    return 0;
}
```
