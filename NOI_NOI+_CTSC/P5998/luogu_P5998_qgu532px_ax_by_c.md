考虑快速找出有交的矩形，这样均摊是对的。考虑对 $x$ 做扫描线并用线段树维护 $y$，每次找出有交集的矩形的并。

我们知道两个有交的区间在线段树上必有存在祖孙关系的定位点（补充证明：必有交集区间的祖先成为定位点），于是对线段树上每个点维护点信息和子树信息，修改时修改所有经过点的子树信息和定位点的点信息，查询时查询所有经过点的点信息和定位点的子树信息即可。

具体的，按照 $x_2$ 排序并对节点用栈维护该点为定位点的矩形和该点子树中的矩形，显然此时每个栈中矩形的 $x_2$ 单调递增，于是可能有交的矩形一定在栈顶，删除可以使用懒删除。

均摊复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define clr clear
#define ins insert
using namespace std;
namespace ax_by_c{
typedef pair<int,int> pii;
constexpr int inf=1e9;
constexpr int N=4e5+5;
struct node{int xl,xr,yl,yr;}a[N];
bool cmp(const node &p,const node &q){return p.xr<q.xr;}
bool cmp_(const node &p,const node &q){if(p.xl==q.xl){if(p.xr==q.xr){if(p.yl==q.yl)return p.yr<q.yr;return p.yl<q.yl;}return p.xr<q.xr;}return p.xl<q.xl;}
void meg(node &p,node q){p.xl=min(p.xl,q.xl),p.xr=max(p.xr,q.xr),p.yl=min(p.yl,q.yl),p.yr=max(p.yr,q.yr);}
int n,hsh[N],hc;
vector<pii>I[N*4],TI[N*4];bool rem[N];
vector<node>ans;
void chk(vector<pii> &A){while(A.size()&&rem[A.back().second])A.pop_back();}
node Q(int u,int l,int r,int ql,int qr,int w){
    if(ql<=l&&r<=qr){
        node res={inf,0,inf,0};
        chk(TI[u]);while(TI[u].size()&&TI[u].back().first>w)meg(res,a[TI[u].back().second]),rem[TI[u].back().second]=1,chk(TI[u]);
        return res;
    }
    node res={inf,0,inf,0};
    chk(I[u]);while(I[u].size()&&I[u].back().first>w)meg(res,a[I[u].back().second]),rem[I[u].back().second]=1,chk(I[u]);
    int mid=l+((r-l)>>1);
    if(ql<=mid)meg(res,Q(u<<1,l,mid,ql,qr,w));
    if(mid+1<=qr)meg(res,Q(u<<1|1,mid+1,r,ql,qr,w));
    return res;
}
void upd(int u,int l,int r,int ql,int qr,pii w){
    TI[u].pb(w);if(ql<=l&&r<=qr)return I[u].pb(w);
    int mid=l+((r-l)>>1);
    if(ql<=mid)upd(u<<1,l,mid,ql,qr,w);
    if(mid+1<=qr)upd(u<<1|1,mid+1,r,ql,qr,w);
}
void main(){
    scanf("%d",&n);
    rep(i,1,n)scanf("%d%d%d%d",&a[i].xl,&a[i].xr,&a[i].yl,&a[i].yr),hsh[++hc]=a[i].yl,hsh[++hc]=a[i].yr;
    sort(hsh+1,hsh+1+hc),hc=unique(hsh+1,hsh+1+hc)-hsh-1;
    rep(i,1,n)a[i].yl=lower_bound(hsh+1,hsh+1+hc,a[i].yl)-hsh,a[i].yr=lower_bound(hsh+1,hsh+1+hc,a[i].yr)-hsh;
    sort(a+1,a+1+n,cmp);
    rep(i,1,n){
        node tmp=Q(1,1,hc,a[i].yl+1,a[i].yr,a[i].xl);
        while(tmp.xr)meg(a[i],tmp),tmp=Q(1,1,hc,a[i].yl+1,a[i].yr,a[i].xl);
        upd(1,1,hc,a[i].yl+1,a[i].yr,{a[i].xr,i});
    }
    rep(i,1,n)if(!rem[i])ans.pb(a[i]);
    sort(ans.begin(),ans.end(),cmp_);
    printf("%d\n",(int)ans.size());
    for(auto it:ans)printf("%d %d %d %d\n",it.xl,it.xr,hsh[it.yl],hsh[it.yr]);
}
}
int main(){
    ax_by_c::main();
    return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" cormorant.cpp -o cormorant.exe
cormorant.exe
*/
```
