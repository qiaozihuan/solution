考虑令 $f_i$ 表示强制第 $i$ 天做菜的最大收益，则有 $f_{i} \leftarrow f_{j-1}+(F_j+j)C_i -iC_i$，要求 $F_j+j \ge L_i+i$。

转移方程是一次函数最值的形式，但对直线斜率有所限制。
::::error[错误思路]
用李超树维护凸壳，在凸壳上二分找到第一条 $k\ge L_i+i$ 的直线。但这是错误的，因为答案不一定在全局下凸壳上。反例考虑三线共点。
::::
相当于维护三维偏序状信息，考虑使用 cdq 分治去掉限制。具体地，递归左半边后处理跨区间贡献，把左半边按 $F_x+x$ 排序，右半边按 $L_y+y$ 排序，使用双指针把符合条件的左半边加入李超树即可，然后再递归右半边。注意处理转移时 $j=i$ 的情况。

时间复杂度 $O(n \log^2 n)$，空间复杂度 $O(n)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define int long long
#define pb emplace_back
using namespace std;
const int N=3e5+10,inf=1e18;
int n,F[N],C[N],L[N],f[N];
int FR;
#define lc x<<1
#define rc x<<1|1
#define mid ((l+r)>>1)
struct node
{
    int k,b;
    int get(int x){return k*x+b;}
}tr[N<<2];
void build(int x,int l,int r)
{
    tr[x].k=0,tr[x].b=-inf;
    if(l==r) return;
    build(lc,l,mid),build(rc,mid+1,r);
}
vector<int> usd;
void ins(int x,int l,int r,node nw)
{
    if(tr[x].get(mid)<nw.get(mid)) swap(tr[x],nw),usd.pb(x);
    if(l==r) return;
    if(tr[x].get(l)<nw.get(l)) ins(lc,l,mid,nw);
    if(tr[x].get(r)<nw.get(r)) ins(rc,mid+1,r,nw);
}
int ask(int x,int l,int r,int p)
{
    int res=tr[x].get(p);
    if(l==r) return res;
    if(p<=mid) res=max(res,ask(lc,l,mid,p));
    else res=max(res,ask(rc,mid+1,r,p));
    return res;
}
int idl[N],idr[N];
void solve(int l,int r)
{
    if(l==r)
    {
        if(F[l]>=L[l]) f[l]=max(f[l],f[l-1]+F[l]*C[l]);
        return;
    }
    solve(l,mid);
    usd.clear();
    rep(i,l,mid) idl[i]=i;
    sort(idl+l,idl+mid+1,[&](int x,int y){return F[x]+x>F[y]+y;});
    rep(i,mid+1,r) idr[i]=i;
    sort(idr+mid+1,idr+r+1,[&](int x,int y){return L[x]+x>L[y]+y;});
    int p=l;
    rep(i,mid+1,r)
    {
        int x=idr[i];
        while(p<=mid&&F[idl[p]]+idl[p]>=L[x]+x)
        {
            ins(1,1,FR,(node){F[idl[p]]+idl[p],f[idl[p]-1]});
            p++;
        }
        f[x]=max(f[x],ask(1,1,FR,C[x])-x*C[x]);
    }
    for(auto x:usd) tr[x]={0,-inf};
    solve(mid+1,r);
}
signed main()
{
    cin>>n;
    rep(i,1,n) cin>>F[i];
    rep(i,1,n) cin>>C[i],FR=max(FR,C[i]);
    rep(i,1,n) cin>>L[i];
    rep(i,1,n) f[i]=-inf;
    build(1,1,FR);
    solve(1,n);
    if(f[n]<0) cout<<"Impossible\n";
    else cout<<f[n]<<"\n";
    return 0;
}
``````
::::
