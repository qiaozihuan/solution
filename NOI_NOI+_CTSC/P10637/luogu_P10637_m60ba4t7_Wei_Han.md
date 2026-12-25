一百万个套路和在一起。

假设 $l_1 = r_1$，那么我们可以对 $l_2,r_2$ 差分，然后将问题转为形如查询 $[l,r]$ 内 $\max - \min$ 的值，直接覆盖的话不好做，考虑单调栈维护，栈内维护每个最大值控制的极大区间，然后在弹栈过程中做区间加减法就可以代替区间覆盖的作用，且极长连续段只会有 $O(n)$ 次更新，因此我们只需要线段树区间加法区间求和，这个问题甚至可以 BIT 做到小常数 $O(n\log n)$。

然后回到原题，现在我们要加上 $[l_1,r_1]$ 的限制，即查询形如 $i \in [a,b]$，求 $[i,c]$ 的 $\max - \min$ 和，这就是经典的子区间变形问题，将扫描线的过程记作时刻，每个时刻记一下历史和即可，复杂度 $O(n + t\log n)$。

```cpp
const ll N=1e6+5,M=1e5+5;
ll n=1e5,q,a[N],fst=1023,sec=1025,l1,l2,r1,r2,ans[N];
vector<tuple<ll,ll,ll,ll>> Q[N];
struct node{ll l,r,val;}now;stack<node> st1,st2;
struct SGT{ll l,r,sum,hsum,lz,hlz,up;}tree[N<<2];
#define rt tree[root]
#define ls tree[root<<1]
#define rs tree[root<<1|1]
inline void pushup(ll root){rt.sum=ls.sum+rs.sum,rt.hsum=ls.hsum+rs.hsum;}
inline void mdf(ll root,ll lz,ll hlz,ll up)
{
    rt.hlz+=hlz+up*rt.lz,rt.hsum+=up*rt.sum+hlz*(rt.r-rt.l+1);
    rt.sum+=lz*(rt.r-rt.l+1),rt.up+=up,rt.lz+=lz;
}
inline void pd(ll root){ll lz=rt.lz,hlz=rt.hlz,up=rt.up;mdf(root<<1,lz,hlz,up),mdf(root<<1|1,lz,hlz,up),rt.lz=rt.hlz=rt.up=0;}
inline void build(ll root,ll l,ll r){rt.l=l,rt.r=r;if(l==r)return;ll mid=l+r>>1;build(root<<1,l,mid),build(root<<1|1,mid+1,r);pushup(root);}
inline void upd(ll root,ll x,ll y,ll k){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return mdf(root,k,0,0);ll mid=l+r>>1;pd(root);if(x<=mid) upd(root<<1,x,y,k);if(y>mid) upd(root<<1|1,x,y,k);pushup(root);}
inline ll ask(ll root,ll x,ll y){ll l=rt.l,r=rt.r;if(x<=l&&y>=r) return rt.hsum;ll mid=l+r>>1,ans=0;pd(root);if(x<=mid) ans+=ask(root<<1,x,y);if(y>mid) ans+=ask(root<<1|1,x,y);return ans;}
signed main(){
    read(q);fo(1,i,n) a[i]=(fst^sec),_M(fst,1023ll),_M(sec,1025ll);build(1,1,n);
    fo(1,i,q) read(l1,r1,l2,r2),Q[l2-1].pb({l1,r1,-1,i}),Q[r2].pb({l1,r1,1,i});
    fo(1,i,n)
    {
        now={i,i,a[i]};while(st1.size()&&a[i]>st1.top().val) now.l=st1.top().l,upd(1,st1.top().l,st1.top().r,a[i]-st1.top().val),st1.pop();st1.push(now);
        now={i,i,a[i]};while(st2.size()&&a[i]<st2.top().val) now.l=st2.top().l,upd(1,st2.top().l,st2.top().r,st2.top().val-a[i]),st2.pop();st2.push(now);
        mdf(1,0,0,1);for(auto [l,r,k,id]:Q[i]) ans[id]+=ask(1,l,r)*k;
    }fo(1,i,q) wr(ans[i]),pr;
    return 0;
}
```
