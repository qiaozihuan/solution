这道题最开始是同学让我看的，这不是一眼 ODT 吗？

用 ODT 维护区间左右端点和左端点开始运行的时间。  

分裂的时候，例如，$[l,r]$ 分成 $[l,pos-1],[pos,r]$，此时 $[pos,r]$ 的时间 $t$ 要加上 $pos-l$。

修改的时候，我们不直接把区间推平，而是先遍历原本的每个区间，求出机器运行时间的差值。

求出了差值能怎样求答案呢？

我的做法是把询问离线下来从小到大排好序，然后就是要对一段前缀加上 $r-l+1$，二分出位置，用差分维护即可。

写代码的时候注意特判第一次运行的情况。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
struct node{
    int l,r;
    mutable int v;
    node (int x,int y=-1,int z=0){
        l=x,r=y,v=z;
    }
    bool operator < (const node &t) const {
        return l<t.l;
    }
};
struct query{
    int x,ans,idx;
    bool operator < (const query &t) const { 
        return x<t.x;
    }
}q[N];
bool cmp(query x,query y){
    return x.idx<y.idx;
}
struct update{
    int l,r,t;
}v[N];
set<node> odt;
int Q;
auto split(int pos){
    auto it=odt.lower_bound(node(pos));
    if(it!=odt.end()&&it->l==pos) return it;
    it--;
    int l=it->l,r=it->r,v=it->v;
    odt.erase(it),odt.insert(node(l,pos-1,v));
    if(v!=-1) return odt.insert(node(pos,r,v+pos-l)).first;
    else return odt.insert(node(pos,r,-1)).first;
}
void assign(int l,int r,int v){
    auto itr=split(r+1),itl=split(l);
    for(auto it=itl;it!=itr;it++){
        if(it->v==-1) continue;
        int t=v+it->l-l,k=t-it->v-1;
        int pos=upper_bound(q+1,q+Q+1,k,[](int x,query y){
            return x<y.x;
        })-q;
        q[1].ans+=it->r-it->l+1;
        if(pos!=Q+1) q[pos].ans-=it->r-it->l+1;
    }
    odt.erase(itl,itr),odt.insert(node(l,r,v));
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int n,m,t=1;
    cin >>n>>m>>Q;
    for(int i=1;i<=m;i++) cin >>v[i].l>>v[i].r,v[i].t=t,t=t+v[i].r-v[i].l+1;
    for(int i=1;i<=Q;i++) cin >>q[i].x,q[i].idx=i;
    sort(q+1,q+Q+1),odt.insert(node(1,n,-1));
    for(int i=1;i<=m;i++) assign(v[i].l,v[i].r,v[i].t);
    for(int i=1;i<=Q;i++) q[i].ans+=q[i-1].ans;
    sort(q+1,q+Q+1,cmp);
    for(int i=1;i<=Q;i++) cout <<q[i].ans<<" ";
    return 0;
}
```
:::
