AT_joi2020ho_e & P6881 & P15133

令 $l\gets l+t-1,t\gets t-1$ 并改变大小关系，本题可以变为另外两题的形式。下文题解是另外两题的形式，代码是本题的。

考虑横坐标位置纵坐标时间的二维平面，考察每个值贡献的范围。

找出左右两边首个比其大的位置 $L_i,R_i$，则对于每个时间，贡献区间的左右边界 $l,r$ 分别被 $L_i,R_i$ 限制。

设 $l$ 在 $p$ 时刻之后每次 $+1$，$r$ 在 $q$ 时刻之后停止每次 $+1$，则有以下两种形态（上下方向画反了）：

![](https://cdn.luogu.com.cn/upload/image_hosting/wsparu2f.png)

上下两个三角形共有 $O(\sum\min(i-L_i,R_i-i))$ 行，相当于在笛卡尔树上启发式合并，共有 $O(n\log n)$ 行，直接暴力拆。

此时每行要跑一维偏序，本质排序双指针，合起来桶排即可 $O(n\log n)$。

将平行四边形变换为长方形，扫描线线段树维护做到 $O(n\log n)$。

感觉写慢了，跑了 2log 的一半时间。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
#define clr clear
#define SZ(x) (int)((x).size())
#define fir first
#define sec second
using namespace std;
namespace c0dE1ng{
typedef long long ll;typedef vector<int> arr;
constexpr int N=1e5+5;
struct DS1{
    struct node{ll s,z;}tr[N*8];
    void pu(int u){tr[u].s=tr[u<<1].s+tr[u<<1|1].s;}
    void pd_(int u,int L,ll z){tr[u].s+=z*L,tr[u].z+=z;}
    void pd(int u,int l,int r){int mid=l+r>>1;pd_(u<<1,mid-l+1,tr[u].z),pd_(u<<1|1,r-mid,tr[u].z),tr[u].z=0;}
    void bld(int u,int l,int r){
        tr[u].z=0;if(l==r)return tr[u].s=0,void();int mid=l+r>>1;
        bld(u<<1,l,mid),bld(u<<1|1,mid+1,r),pu(u);
    }
    void add(int u,int l,int r,int ql,int qr,ll z){
        if(ql<=l&&r<=qr)return pd_(u,r-l+1,z);int mid=l+r>>1;pd(u,l,r);
        if(ql<=mid)add(u<<1,l,mid,ql,qr,z);if(mid+1<=qr)add(u<<1|1,mid+1,r,ql,qr,z);pu(u);
    }
    ll Q(int u,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr)return tr[u].s;int mid=l+r>>1;pd(u,l,r);ll res=0;
        if(ql<=mid)res+=Q(u<<1,l,mid,ql,qr);if(mid+1<=qr)res+=Q(u<<1|1,mid+1,r,ql,qr);return res;
    }
}tr;
arr meg(const arr &a,const arr &b){
    arr c(SZ(a)+SZ(b));int i=0,j=0,k=0;
    while(i<SZ(a)&&j<SZ(b))c[k++]=a[i]<b[j]?a[i++]:b[j++];
    while(i<SZ(a))c[k++]=a[i++];while(j<SZ(b))c[k++]=b[j++];
    c.erase(unique(c.begin(),c.end()),c.end());return c;
}
int n,q,a[N],L[N],R[N],stk[N],top;
struct node{int l,r,z;};vector<node>u1[N],u2[N];
int ql[N],qr[N];ll qans[N];vector<int>qs[N];
struct NODE{int p,z;};vector<NODE>buc[N],us[N];
bool cmpl(int x,int y){return ql[x]<ql[y];}
bool cmpr(int x,int y){return qr[x]<qr[y];}
void main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>q;rep(i,1,n)cin>>a[i];rep(i,1,q){int t;cin>>ql[i]>>qr[i]>>t,ql[i]=ql[i]+t-1,t--;qs[t].pb(i);}
    rep(i,1,n){while(top&&a[stk[top]]>=a[i])top--;L[i]=top?stk[top]:-n,stk[++top]=i;}
    top=0;per(i,n,1){while(top&&a[stk[top]]>a[i])top--;R[i]=top?stk[top]:n+1,stk[++top]=i;}
    rep(i,1,n){
        int p=i-1-L[i],q=R[i]-1-i;
        if(p>=q){
            u1[q+1].pb({i,i+q,a[i]}),u1[min(n,p)+1].pb({i,i+q,-a[i]});
            rep(j,0,min(n,q))buc[i].pb({j,a[i]}),buc[i+j+1].pb({j,-a[i]});
            rep(j,p+1,min(n,p+q))buc[i+j-p].pb({j,a[i]}),buc[i+q+1].pb({j,-a[i]});
        }
        else{
            u2[p+1].pb({i-p,i,a[i]}),u2[min(n,q)+1].pb({i-p,i,-a[i]});
            rep(j,0,min(n,p))buc[i].pb({j,a[i]}),buc[i+j+1].pb({j,-a[i]});
            rep(j,q+1,min(n,p+q))buc[i+j-p].pb({j,a[i]}),buc[i+q+1].pb({j,-a[i]});
        }
    }
    rep(i,1,n)for(auto a:buc[i])us[a.p].pb({i,a.z});
    rep(_,0,n){
        arr ls=qs[_],rs=qs[_];sort(ls.begin(),ls.end(),cmpl),sort(rs.begin(),rs.end(),cmpr);
        arr pos,tmp;for(auto a:ls)pos.pb(ql[a]);for(auto a:rs)tmp.pb(qr[a]+1);pos=meg(pos,tmp);
        tmp.clr();for(auto a:us[_])tmp.pb(a.p);pos=meg(pos,tmp);if(pos.empty())continue;
        vector<ll>sum(SZ(pos));for(int i=0,j=0;i<SZ(pos);i++)
        while(j<SZ(us[_])&&us[_][j].p==pos[i])sum[i]+=us[_][j++].z;
        rep(i,0,SZ(pos)-2)sum[i+1]+=sum[i],sum[i]*=(pos[i+1]-pos[i]);sum[SZ(pos)-1]*=n-pos.back()+1;
        per(i,SZ(pos)-2,0)sum[i]+=sum[i+1];for(int i=0,jl=0,jr=0;i<SZ(pos);i++){
            while(jl<SZ(ls)&&ql[ls[jl]]==pos[i])qans[ls[jl++]]+=sum[i];
            while(jr<SZ(rs)&&qr[rs[jr]]+1==pos[i])qans[rs[jr++]]-=sum[i];
        }
    }
    tr.bld(1,1,n);rep(_,0,n){
        for(auto a:u1[_])tr.add(1,1,n,a.l,a.r,a.z);
        for(auto a:qs[_])qans[a]+=tr.Q(1,1,n,ql[a],qr[a]);
    }
    tr.bld(1,1,n*2);rep(_,0,n){
        for(auto a:u2[_])tr.add(1,1,n*2,a.l+n,a.r+n,a.z);
        for(auto a:qs[_])qans[a]+=tr.Q(1,1,n*2,ql[a]-_+n,qr[a]-_+n);
    }
    rep(i,1,q)cout<<qans[i]<<'\n';
}
}
int main(){
    auto _Tbe=TIME;c0dE1ng::main();auto _Ted=TIME;
    return cerr<<"\nTIME:"<<_Ted-_Tbe<<"ms\n",0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static A.cpp -o %;size %;./% < A.in > A.out
*/
```
:::
