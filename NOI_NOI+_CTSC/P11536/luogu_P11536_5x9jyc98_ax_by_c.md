NOI 模拟赛 T1，用时约 40min。

下文称 $L=s,R=e$。

考虑一个暴力：一开始 $p=L-1$，每次 $p\rightarrow \max_{l\le p+1,r\le R} r$，最后判断 $p=R$。

观察这个算法，考虑对右端点扫描线，就不用管 $r\le R$ 的限制了。

考虑对每个 $L$ 记录最后的 $p$，记为 $a_L$。

那么 $[l,r]$ 相当于对 $1\le i\le l,l-1\le a_i$ 执行 $a_i\leftarrow\max(a_i,r)$。

找不到什么好的性质了，所以考虑直接用数据结构解决。相当于每次给前缀中 $\ge x$ 的数与 $y$ 取 max，保证 $x<y$，$y$ 不降。

由于 $y$ 不降所以可以直接看成赋值。考虑类似 beats 的东西，线段树每个节点维护区间最大值，次大值和最大值赋值标记。每次暴力递归到只有最大值 $\ge x$，然后打标记即可。

但是萌新真的没学过 beats 不会算复杂度，只知道 2log 顶天了。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
typedef pair<int,int> pii;
const int N=5e5+5;
int n,m,q;
vector<int>ls[N];
vector<pii>qs[N];
bool ans[N];
struct DS1{
    struct node{
        int mx,se,tag;
    }tr[N*4];
    void pu(int u){
        tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx);
        tr[u].se=-1;
        if(tr[u<<1].mx!=tr[u].mx)tr[u].se=max(tr[u].se,tr[u<<1].mx);
        else tr[u].se=max(tr[u].se,tr[u<<1].se);
        if(tr[u<<1|1].mx!=tr[u].mx)tr[u].se=max(tr[u].se,tr[u<<1|1].mx);
        else tr[u].se=max(tr[u].se,tr[u<<1|1].se);
    }
    void pd_(int u,int x){
        if(x==-1)return ;
        tr[u].mx=x;
        tr[u].tag=x;
    }
    void pd(int u){
        bool x1=0,x2=0;
        if(tr[u<<1].mx>=tr[u<<1|1].mx)x1=1;
        if(tr[u<<1|1].mx>=tr[u<<1].mx)x2=1;
        if(x1)pd_(u<<1,tr[u].tag);
        if(x2)pd_(u<<1|1,tr[u].tag);
        tr[u].tag=-1;
    }
    void bld(int u,int l,int r){
        tr[u].tag=-1;
        if(l==r){
            tr[u].mx=l-1;
            tr[u].se=-1;
            return ;
        }
        int mid=l+((r-l)>>1);
        bld(u<<1,l,mid);
        bld(u<<1|1,mid+1,r);
        pu(u);
    }
    void upd(int u,int l,int r,int ql,int qr,int x,int y){
        if(ql<=l&&r<=qr){
            if(tr[u].mx<x)return ;
            if(tr[u].se<x){
                pd_(u,y);
                return ;
            }
            pd(u);
            int mid=l+((r-l)>>1);
            upd(u<<1,l,mid,ql,qr,x,y);
            upd(u<<1|1,mid+1,r,ql,qr,x,y);
            pu(u);
            return ;
        }
        pd(u);
        int mid=l+((r-l)>>1);
        if(ql<=mid)upd(u<<1,l,mid,ql,qr,x,y);
        if(mid+1<=qr)upd(u<<1|1,mid+1,r,ql,qr,x,y);
        pu(u);
    }
    int Q(int u,int l,int r,int p){
        if(l==r)return tr[u].mx;
        pd(u);
        int mid=l+((r-l)>>1);
        if(p<=mid)return Q(u<<1,l,mid,p);
        else return Q(u<<1|1,mid+1,r,p);
    }
}tr;
void main(){
    scanf("%d %d %d",&n,&m,&q);
    for(int i=1,l,r;i<=m;i++){
        scanf("%d %d",&l,&r);
        ls[r].push_back(l);
    }
    for(int i=1,l,r;i<=q;i++){
        scanf("%d %d",&l,&r);
        qs[r].push_back({l,i});
    }
    tr.bld(1,1,n);
    for(int r=1;r<=n;r++){
        for(auto l:ls[r])tr.upd(1,1,n,1,l,l-1,r);
        for(auto it:qs[r])if(tr.Q(1,1,n,it.first)==r)ans[it.second]=1;
    }
    for(int i=1;i<=q;i++){
        if(ans[i])puts("YES");
        else puts("NO");
    }
}
}
int main(){
    ax_by_c::main();
    return 0;
}
```
