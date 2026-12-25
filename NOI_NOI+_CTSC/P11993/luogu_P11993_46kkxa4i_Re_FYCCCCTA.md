[P11993 [JOIST 2025] 迁移计划 / Migration Plan](https://www.luogu.com.cn/problem/P11993)

---

~~怎么题解区各位大佬都提到了 bfs 序？我是看见线段树合并的标签才进来的。~~

直接维护每个节点不好做，但我们注意到每次迁移都是将一种深度的节点合并到另一种深度的节点上，这和 [P3201 [HNOI2009] 梦幻布丁](https://www.luogu.com.cn/problem/P3201) 很像，我们不妨考虑与 P3201 相似的做法：对每种深度的节点建立一颗动态开点的权值线段树，维护区间和。迁移就是合并两颗线段树，迁入就是单点加，调查就是查询子树和。

因为要查询子树和，所以应以 dfs 序为下标，这样就转换成了区间和。

简单理解一下调查操作为什么是查询子树和：每次迁移都是将某些节点合并到它的一个祖先。而对于线段树合并来说，这些被合并的节点都会累加在它们祖先深度的那颗线段树上。所以调查它们的祖先时就查询祖先深度的那颗线段树上祖先的子树和即可。

---
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a);i<=(b);i++)
#define REV(i,a,b) for(int i=(a);i>=(b);i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define mkp make_pair
#define endl '\n'
#define mid ((l+r)>>1)
#define outval(x) cout<<(#x)<<'='<<x<<endl;
#define outarr(a,be,ed)\
cout<<(#a)<<'=';\
FOR(i,be,ed)cout<<a[i]<<' ';\
cout<<endl;
const int N=2e6+5;
int n,q,dfn[N],dep[N],sz[N],tot,cnt,rt[N];
vector<int> e[N];
struct SegTree{
    int sum[N<<5],ls[N<<5],rs[N<<5];
    void push_up(int p){
        sum[p]=sum[ls[p]]+sum[rs[p]];
    }
    void update(int &p,int l,int r,int x,int k){
        if(!p) p=++cnt;
        if(l==r&&l==x){
            sum[p]+=k;
            return;
        }
        if(x<=mid) update(ls[p],l,mid,x,k);
        else update(rs[p],mid+1,r,x,k);
        push_up(p);
    }
    int merge(int a,int b,int l,int r){
        if(!a) return b;
        if(!b) return a;
        if(l==r){
            sum[a]+=sum[b];
            return a;
        }
        ls[a]=merge(ls[a],ls[b],l,mid);
        rs[a]=merge(rs[a],rs[b],mid+1,r);
        push_up(a);
        return a;
    }
    int query(int p,int l,int r,int x,int y){
        if(x<=l&&r<=y) return sum[p];
        int res=0;
        if(x<=mid) res+=query(ls[p],l,mid,x,y);
        if(y>mid) res+=query(rs[p],mid+1,r,x,y);
        return res;
    }
}t;
void dfs(int u,int fa){
    dfn[u]=++tot; dep[u]=dep[fa]+1; sz[u]=1;
    for(int v:e[u])
        if(v!=fa){
            dfs(v,u);
            sz[u]+=sz[v];
        }
    --dep[u];
}
signed main(){
    CLOSE_TIE
    cin>>n;
    FOR(i,2,n){
        int p;
        cin>>p;
        e[p].psbk(i);
        e[i].psbk(p);
    }
    dfs(1,0);
    FOR(i,1,n){
        int k;
        cin>>k;
        t.update(rt[dep[i]],1,n,dfn[i],k);
    }
    cin>>q;
    FOR(i,1,q){
        int op,x,y;
        cin>>op;
        if(op==1){
            cin>>x>>y;
            rt[y]=t.merge(rt[y],rt[x],1,n);
            rt[x]=0;
        }else if(op==2){
            cin>>x>>y;
            t.update(rt[dep[x]],1,n,dfn[x],y);
        }else{
            cin>>x;
            cout<<t.query(rt[dep[x]],1,n,dfn[x],dfn[x]+sz[x]-1)<<endl;
        }
    }
    return 0;
}
```
