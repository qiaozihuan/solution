听 lxl 在多校讲完函数复合这个科技，便想到这个题。

### 序列型函数复合

- 给定一个序列，第 $i$ 个位置是一个函数 $F_i(x)$。
- 对于每次询问，给定 $l,r,x$，求出 $F_r(\cdots F_{l+1}(F_{l}(x))\cdots)$。
- 允许离线。

这类题一般用如下套路解决。

- 将所有询问离线。
- 对序列进行扫描线，当扫到第 $i$ 个位置时，进行如下操作。
   1. 将所有询问中 $l=i$ 的 $x$ 插入平衡树中。
   2. 将所有符合函数条件的 $x$ 打上标记。
   3. 将所有询问中 $r=i$ 的 $x$ 取出来。

对于第三种操作，为了方便定位询问，可以在插入时记录询问被插入到的位置。

### 对于本题

显然每个位置是一个分段函数，然后套用上面的操作即可。注意这里的平衡树还需要维护一个 fa 来记录平衡树节点的父亲，以便查询时将节点祖先的标记 pushdown 下来。

时间复杂度 $O(n\log m)$，空间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,s,t,p) for(int i = s;i <= t;i += p)
#define drep(i,s,t,p) for(int i = s;i >= t;i -= p)
#ifdef LOCAL
    auto I = freopen("in.in","r",stdin),O = freopen("out.out","w",stdout);
#else
    auto I = stdin,O = stdout;
#endif
using ll = long long;using ull = unsigned long long;
using db = long double;using ldb = long double;
const int N = 5e5 + 10;
int st[N],n,m,a[N];
int ans[N],tid[N];
vector<pair<int,int> > Ad[N],De[N];
struct FHQ_Treap{
    struct node{
        int ls,rs,siz,val,pri,lz,fa;
        node(int L,int R,int S,int V,int P,int Z,int F = 0)
            :ls(L),rs(R),siz(S),val(V),pri(P),lz(Z),fa(F){}
        #define ls(x) tree[x].ls
        #define rs(x) tree[x].rs
        #define siz(x) tree[x].siz
        #define val(x) tree[x].val
        #define pri(x) tree[x].pri
        #define lz(x) tree[x].lz
        #define fa(x) tree[x].fa
    };vector<node> tree;
    #define eb emplace_back
    int tot,rt;
    FHQ_Treap(){tree.eb(0,0,0,0,0,0);rt = 0;}
    int New(int val){tot++;tree.eb(0,0,1,val,rand(),0);return tot;}
    void P(int p){siz(p) = siz(ls(p)) + siz(rs(p)) + 1;fa(ls(p)) = fa(rs(p)) = p;}
    void mk(int p,int val){if(!p) return;lz(p) += val,val(p) += val;}
    void D(int p){if(lz(p)) mk(ls(p),lz(p)),mk(rs(p),lz(p)),lz(p) = 0;}
    void split(int p,int val,int &x,int &y){
        if(!p) return x = y = 0,void();
        D(p);
        if(val(p) <= val) x = p,split(rs(p),val,rs(x),y);
        else y = p,split(ls(p),val,x,ls(y));
        P(p);
    }
    int Merge(int x,int y){
        if(!x || !y) return x|y;
        if(pri(x) < pri(y)) return D(x),rs(x) = Merge(rs(x),y),P(x),x;
        else return D(y),ls(y) = Merge(x,ls(y)),P(y),y;
    }
    int insert(int val){
        int x,y;split(rt,val,x,y);
        int res = New(val);
        rt = Merge(Merge(x,res),y);
        return res;
    }
    void upd(int val){
        int x,y,z;
        split(rt,val,x,y);split(x,val-1,x,z);
        mk(x,1);mk(y,-1);rt = Merge(Merge(x,z),y);
    }
    int qry(int x){
        int k = 0;
        for(;st[++k] = x;x = fa(x));
        for(;k;D(st[k--]));return val(st[1]);
    }
}fhq;
signed main(){
    cin.tie(nullptr)->sync_with_stdio(false);
    srand(24320);
    cin>>n>>m;
    rep(i,1,n,1) cin>>a[i];
    rep(i,1,m,1){
        int l,r,c;cin>>l>>r>>c;
        Ad[l].eb(c,i);De[r].eb(c,i);
    }
    rep(i,1,n,1){
        for(auto [val,id]:Ad[i]) tid[id] = fhq.insert(val);
        fhq.upd(a[i]);
        for(auto [val,id]:De[i]) ans[id] = fhq.qry(tid[id]);
    }
    rep(i,1,m,1) cout<<ans[i]<<'\n';
}
```
