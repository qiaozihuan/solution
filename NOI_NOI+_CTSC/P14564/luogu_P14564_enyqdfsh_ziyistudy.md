模拟赛复盘。

先考虑没有同时的情况，考虑一个最基本的 dp。$f_{i,j}$ 表示一只手在 $b_i$ 上，另一只手在位置 $j$ 的最小移动次数，转移是显然的：
1. 把在 $b_{i-1}$ 的手移过来：$f_{i,j}=f_{i-1,j}+d(b_i,b_{i-1})$。
2. 一只手还放在 $b_{i-1}$，移动另一只手：$f_{i,b_{i-1}}=\min f_{i-1,j}+d(b_i,j)$。
发现可以线段树优化转移，第一个操作维护是容易的。第二个操作发现这个 $d$ 不好搞，发现可以拆成 $4$ 个区间，但发现每个点会减去或加上自己的下标，所以可以预处理线段树时建立三个 $\min$，其中有两个分别附上初始值 $i$ 和 $-i$ 即可。
最后考虑如何处理两只手同时的情况，发现我们可以钦定一个顺序，然后第二只手不进行第一种转移即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define Int __int128
#define pb push_back
#define eb emplace_back
#define all(x) (x).begin(),(x).end()
#define fi first
#define se second
#define SZ(x) ((int)(x).size())
typedef vector<int> VI;
typedef long long ll;
typedef pair<int,int> PII;
const ll MOD=998244353;
// head
const int N=3e5+5,INF=1e18;
int n;
PII a[N];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define mid (l+r>>1)
struct node{int mn,mn1,mn2;};
struct Seg_tree
{
    node ans[N<<2];int tg[N<<2];
    node merge(node x,node y)
    {
        node z;
        z.mn=min(x.mn,y.mn);
        z.mn1=min(x.mn1,y.mn1);
        z.mn2=min(x.mn2,y.mn2);
        return z;
    }
    void push_up(int pos)
    {
        ans[pos]=merge(ans[ls(pos)],ans[rs(pos)]);
    }
    void adtg(int pos,int x)
    {
        ans[pos].mn=min(ans[pos].mn+x,INF);
        ans[pos].mn1=min(ans[pos].mn1+x,INF);
        ans[pos].mn2=min(ans[pos].mn2+x,INF);
        tg[pos]=min(tg[pos]+x,INF);
    }
    void push_down(int pos)
    {
        if(tg[pos]){
            adtg(ls(pos),tg[pos]);
            adtg(rs(pos),tg[pos]);
            tg[pos]=0;
        }
    }
    void build(int pos,int l,int r)
    {
        if(l==r) {
            if(l!=1) ans[pos].mn=INF,ans[pos].mn1=INF,ans[pos].mn2=INF;
            else ans[pos].mn=0,ans[pos].mn1=l,ans[pos].mn2=-l;
            return ;
        }
        build(ls(pos),l,mid);
        build(rs(pos),mid+1,r);
        push_up(pos);
    }
    void modify(int pos,int l,int r,int ql,int qr,int x)
    {
        if(ql>qr) return ;
        if(ql<=l&&r<=qr) {adtg(pos,x);return ;}
        push_down(pos);
        if(ql<=mid) modify(ls(pos),l,mid,ql,qr,x);
        if(qr>mid) modify(rs(pos),mid+1,r,ql,qr,x);
        push_up(pos);
    }
    void modify1(int pos,int l,int r,int x,int k)
    {
        if(l==r){
            if(k<ans[pos].mn) ans[pos].mn=k,ans[pos].mn1=k+x,ans[pos].mn2=k-x;
            return ;
        }
        push_down(pos);
        if(x<=mid) modify1(ls(pos),l,mid,x,k);
        else modify1(rs(pos),mid+1,r,x,k);
        push_up(pos);
    }
    node query(int pos,int l,int r,int ql,int qr)
    {
        if(ql>qr) return {INF,INF,INF};
        if(ql<=l&&r<=qr) return ans[pos];
        push_down(pos);
        node x1={INF,INF,INF},x2={INF,INF,INF};
        if(ql<=mid) x1=query(ls(pos),l,mid,ql,qr);
        if(qr>mid) x2=query(rs(pos),mid+1,r,ql,qr);
        return merge(x1,x2);
    }
}tree;
int d(int x,int y)
{
    if(x>y) swap(x,y);
    return min(y-x,x+n-y);
}
int cal(int x)
{
    int l=max(1ll,x-n/2),r=min(n,x+n/2);
    int mn1=INF,mn2=INF,mn3=INF,mn4=INF;
    mn1=tree.query(1,1,n,l,x).mn2+x;
    mn2=tree.query(1,1,n,x+1,r).mn1-x;
    if(1<l) mn3=tree.query(1,1,n,1,l-1).mn1+n-x;
    if(r<n) mn4=tree.query(1,1,n,r+1,n).mn2+n+x;
    return min({mn1,mn2,mn3,mn4});
}
signed main()
{
    cin.tie(nullptr);
    ios::sync_with_stdio(false);

    int c,m;cin>>c>>n>>m;
    for(int i=1;i<=m;i++) cin>>a[i].fi>>a[i].se;
    sort(a+1,a+m+1);a[0].se=n;
    tree.build(1,1,n);
    for(int i=1;i<=m;i++){
        int x=cal(a[i].se);
        if(a[i].fi!=a[i-1].fi) tree.modify(1,1,n,1,n,d(a[i].se,a[i-1].se));
        else tree.ans[1].mn=tree.ans[1].mn1=tree.ans[1].mn2=tree.tg[1]=INF;
        tree.modify1(1,1,n,a[i-1].se,x);
    }
    cout<<tree.ans[1].mn<<'\n';
}
```
