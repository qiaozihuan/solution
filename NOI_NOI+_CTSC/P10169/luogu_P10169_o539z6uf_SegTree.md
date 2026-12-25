注意到 $\min=0$ 和 $\text{mex}=0$ 一定恰好成立一个，考虑分讨。

## Case 1 $\text{mex}=0$
限制等价于 $\min+k\ge \max$，枚举 $\min$，然后使用 ST 表+二分求出向左或向右最远可以扩展到哪里满足条件即可。

因为是枚举 $\min$，所以每次计算的区间一定不会重复，可直接累加。
## Case 2 $\min=0$
限制等价于 $\text{mex}+k\ge\max$，枚举 $\text{mex}$，根据经典结论极短 $\text{mex}$ 区间是 $\mathcal{O}(n)$ 级别的，直接枚举这些区间并求出基于这些区间 $\text{mex}$ 向左向右最远扩展到哪里能保证 $\text{mex}$ 不变，对于前面的限制可以直接 ST 表+二分，即可得到形如 $L_1\le l\le R_1,L_2\le r\le R_2$ 的限制。

注意：这里直接将面积加和会重复，所以需要扫描线求这些矩形覆盖的面积。

实现上需要使用单调栈维护最小值的上一个和下一个更小的位置、ST 表维护区间最大值、主席树求区间 mex、线段树处理扫描线问题，常数较大，时间复杂度和空间复杂度均为 $\mathcal{O}(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define up(i,l,r) for(int i=(l);i<=(r);++i)
#define down(i,l,r) for(int i=(l);i>=(r);--i)
#define p_b push_back
#define pi pair<int,int>
#define m_p make_pair
#define p1 first
#define p2 second
using namespace std;
typedef long long ll;
const int maxn=5e5+10;
inline ll read(){
    ll x=0;short t=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')t=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();
    return x*t;
}
int n,K,a[maxn];
int pre[maxn],suf[maxn],stk[maxn],tp;
struct ST {
    int t[maxn][20],Log[maxn];
    void init(){
        up(i,2,n)Log[i]=Log[i>>1]+1;up(i,1,n)t[i][0]=a[i];
        up(i,1,Log[n])up(j,1,n-(1<<i)+1)t[j][i]=max(t[j][i-1],t[j+(1<<i-1)][i-1]);
    }int qry(int l,int r){
        int k=Log[r-l+1];
        return max(t[l][k],t[r-(1<<k)+1][k]);
    }
}T;
vector<pi>g[maxn];
ll getmin(){
    T.init();tp=0;
    up(i,1,n){
        while(tp&&a[stk[tp]]>a[i])tp--;
        pre[i]=stk[tp],stk[++tp]=i;
    }
    stk[tp=0]=n+1;
    down(i,n,1){
        while(tp&&a[stk[tp]]>=a[i])tp--;
        suf[i]=stk[tp],stk[++tp]=i;
    }
    ll res=0;
    up(i,1,n)if(a[i]){
        int l=pre[i]+1,r=suf[i]-1;
        int mx=a[i]+K;int w1=i,w2=i;
        down(j,19,0)if((w1+(1<<j))<=r&&T.qry(i,w1+(1<<j))<=mx)w1+=(1<<j);
        down(j,19,0)if((w2-(1<<j))>=l&&T.qry(w2-(1<<j),i)<=mx)w2-=(1<<j);
        res+=(i-w2+1)*1ll*(w1-i+1);
    }return res;
}
struct SegTree {
    int RT[maxn],ct;
    struct node {
        int ls,rs,sm;
    }d[maxn*30];
    #define ls(p) d[p].ls
    #define rs(p) d[p].rs
    #define sm(p) d[p].sm
    void pu(int p){
        sm(p)=min(sm(ls(p)),sm(rs(p)));
    }void upd(int l,int s,int t,int &p,int q,int w){
        p=++ct,d[p]=d[q];
        if(s==t){sm(p)=w;return;}
        int mid=s+t>>1;
        if(l<=mid)upd(l,s,mid,ls(p),ls(q),w);else upd(l,mid+1,t,rs(p),rs(q),w);pu(p);
    }int get_mex(int s,int t,int p,int q){
        if(s==t)return s;
        int mid=s+t>>1;
        if(sm(ls(p))>=q)return get_mex(mid+1,t,rs(p),q);return get_mex(s,mid,ls(p),q);
    }int qry(int l,int r){return get_mex(0,n,RT[r],l);}
    void bd(){up(i,1,n)upd(a[i],0,n,RT[i],RT[i-1],i);}
    #undef ls
    #undef rs
    #undef sm
}Tree;
vector<int>P[maxn];
pi binary(int pos,int w){
    pi res(1,n);
    auto it=lower_bound(P[w].begin(),P[w].end(),pos);
    if(it!=P[w].end())res.p2=(*it)-1;
    if(it!=P[w].begin())res.p1=(*(--it))+1;
    return res;
}
vector<pi>INS[maxn];
vector<pi>DEL[maxn];
struct SGT {
    struct node {
        int sm,len;
        int lz;
    }d[maxn<<3];
    #define ls(p) (p<<1)
    #define rs(p) (p<<1|1)
    #define sm(p) d[p].sm
    #define len(p) d[p].len
    #define lz(p) d[p].lz
    void pu(int p){
        if(lz(p))sm(p)=len(p);
        else sm(p)=sm(ls(p))+sm(rs(p));
    }void bd(int l,int r,int p){
        len(p)=r-l+1;
        if(l==r)return;
        int mid=l+r>>1;
        bd(l,mid,ls(p)),bd(mid+1,r,rs(p));
    }void upd(int l,int r,int s,int t,int p,int x){
        if(l<=s&&t<=r){
            lz(p)+=x,pu(p);return;
        }int mid=s+t>>1;
        if(l<=mid)upd(l,r,s,mid,ls(p),x);if(r>=mid+1)upd(l,r,mid+1,t,rs(p),x);pu(p);
    }
}S;
ll getmex(){
    up(i,1,n)if(a[i])g[0].p_b(m_p(i,i));
    up(i,1,n)if(!a[i])g[1].p_b(m_p(i,i));
    up(i,1,n)P[a[i]].p_b(i);
    Tree.bd();up(i,1,n)if(a[i]){
        if(Tree.qry(i,n)<=a[i])continue;
        int x=i;
        down(j,19,0)if(x+(1<<j)<=n&&Tree.qry(i,x+(1<<j))<=a[i])x+=(1<<j);x++;
        g[Tree.qry(i,x)].p_b(m_p(i,x));
    }up(i,1,n)if(a[i]){
        if(Tree.qry(1,i)<=a[i])continue;
        int x=i;
        down(j,19,0)if(x-(1<<j)>=1&&Tree.qry(x-(1<<j),i)<=a[i])x-=(1<<j);x--;
        g[Tree.qry(x,i)].p_b(m_p(x,i));
    }
    up(i,1,n)for(auto it:g[i]){
        auto w=binary(it.p1,i);
        int mx=i+K;if(T.qry(it.p1,it.p2)>mx)continue;
        int lt=it.p1,rt=it.p2;
        down(j,19,0)if(lt-(1<<j)>=w.p1&&T.qry(lt-(1<<j),it.p1)<=mx)lt-=(1<<j);
        down(j,19,0)if(rt+(1<<j)<=w.p2&&T.qry(it.p2,rt+(1<<j))<=mx)rt+=(1<<j);
        INS[lt].p_b(m_p(it.p2,rt)),DEL[it.p1+1].p_b(m_p(it.p2,rt));
    }S.bd(1,n,1);ll res=0;
    up(i,1,n){
        for(auto it:INS[i])S.upd(it.p1,it.p2,1,n,1,1);
        for(auto it:DEL[i])S.upd(it.p1,it.p2,1,n,1,-1);
        res+=S.d[1].sm;
    }return res;
}
void slv(){
    n=read(),K=read();up(i,1,n)a[i]=read();
    ll res1=getmin();
    ll res2=getmex();
    cout<<res1+res2;
}int main(){
    slv();
    return 0;
}
```
