提供一种不用维护直径，易于理解，复杂度单 $\log$ 的做法。

---

考虑超级钢琴那题是怎么做的，核心思想是定义节点 $(l,r,p)$，$[l,r]$ 表示区间，$p$ 表示最优决策点；从堆中取出该节点后将区间分裂为 $[l,p-1],[p+1,r]$，并分别计算新的最优决策点再插入堆中。

为了应用上面的做法，需要快速查询某个点 $i$ 到 $[l,r]$ 中的距离最大的点是哪个点，转化一下，就是查询以 $i$ 点为**根**，查询区间 $[l,r]$ 中**深度最大**的点是什么。

动态**维护深度**，可以想到先求出 $1$ 号节点，然后换根递归下去，从 $u$ 换根到儿子 $v$ 的变化是 $v$ 子树内区间减，子树外区间加。

关于子树操作，不难想到以 **dfs 序编号**为下标，这样子树内的点 dfs 序编号就是一段**连续区间**，也就能把换根操作简化为常数次区间修改。

如果用线段树维护这个过程，在 dfs 序编号作为下标的视角下，每次换根只会带来 $\log n$ 级别个数的节点修改，不难想到用主席树，每次换根都新建一个版本，这样就完美地解决了前面的问题。

接下来就能应用类超级钢琴的做法了，时间复杂度 $O((m+n)\log n)$，空间复杂度 $O(n\log n)$。

需要注意的**细节**，主席树区间修改不能下传懒标记，得标记永久化，当取出的点对 $(u,v)$ 满足 $u<v$ 时才加入答案，直到答案数组大小为 $m$ 为止，容易证明这样至多从堆中取出 $2m$ 次点对。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,l,r) for(int i=(r);i>=(l);--i)
#define pr pair<int,int>
#define fi first
#define se second
#define pb push_back
#define all(x) (x).begin(),(x).end()
#define sz(x) (int)(x).size()
#define bg(x) (x).begin()
#define ed(x) (x).end()

#define N 50010
// #define int long long

int n,m,d[N],dfn[N],id[N],num;
int rt[N],siz[N];

struct edge{
    int t,w;
};
vector<edge>e[N];

struct segt{
    #define mid ((l+r)>>1)

    int cnt;

    struct vid{
        int v,i;

        vid(int pv,int pi){
            v=pv,i=pi;
        }
        vid(){
            ;
        }

        inline bool operator < (const vid& u) const{
            if(v!=u.v){
                return v<u.v;
            }
            return i<u.i;
        }

        inline vid operator + (const int& x) const{
            return vid(v+x,i);
        }
    };

    struct node{
        int l,r,tg;
        vid mx;
    }t[N*100];

    inline void un(int k){
        t[k].mx=max(t[t[k].l].mx,t[t[k].r].mx)+t[k].tg;
    }

    inline void build(int &k,int l,int r){
        k=++cnt;

        if(l==r){
            t[k].mx=vid(d[id[l]],id[l]);
            return;
        }

        build(t[k].l,l,mid);
        build(t[k].r,mid+1,r);

        un(k);
    }

    inline void upd(int &k,int pre,int l,int r,int L,int R,int d){
        k=++cnt;
        t[k]=t[pre];

        if(L>R){
            return;
        }

        if(L<=l&&R>=r){
            t[k].mx=t[k].mx+d;
            t[k].tg+=d;
            return;
        }

        if(L<=mid){
            upd(t[k].l,t[pre].l,l,mid,L,R,d);
        }
        if(R>mid){
            upd(t[k].r,t[pre].r,mid+1,r,L,R,d);
        }

        un(k);
    }

    inline vid ask(int k,int l,int r,int L,int R){
        if(L<=l&&R>=r){
            return t[k].mx;
        }

        vid ans=vid(0,0);

        if(L<=mid){
            ans=ask(t[k].l,l,mid,L,R);
        }
        if(R>mid){
            ans=max(ans,ask(t[k].r,mid+1,r,L,R));
        }

        return ans+t[k].tg;
    }

    #undef mid
}t;

inline void dfs(int k,int fa){
    dfn[k]=++num;
    id[num]=k;
    siz[k]=1;

    for(auto [x,w]:e[k]){
        if(x==fa){
            continue;
        }
        d[x]=d[k]+w;
        dfs(x,k);
        siz[k]+=siz[x];
    }
}

inline void dp(int k,int fa){
    for(auto [x,w]:e[k]){
        if(x==fa){
            continue;
        }

        int l=dfn[x],r=dfn[x]+siz[x]-1;
        rt[x]=rt[k];

        t.upd(rt[x],rt[x],1,n,l,r,-w);
        t.upd(rt[x],rt[x],1,n,1,l-1,w);
        t.upd(rt[x],rt[x],1,n,r+1,n,w);

        dp(x,k);
    }
}

struct node{
    int dis,l,r,p,i;

    node(int vl,int vr,int vi){
        l=vl,r=vr,i=vi;
        auto u=t.ask(rt[i],1,n,l,r);
        p=dfn[u.i],dis=u.v;
    }

    inline bool operator < (const node& u) const{
        return dis<u.dis;
    }
};

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin>>n>>m;
    rep(i,1,n-1){
        int u,v,w;
        cin>>u>>v>>w;
        e[u].pb({v,w});
        e[v].pb({u,w});
    }

    dfs(1,0);
    
    t.build(rt[1],1,n);

    dp(1,0);

    priority_queue<node>q;

    rep(i,1,n){
        q.push(node(1,n,i));
    }

    vector<int>ans;

    while(sz(ans)<m){
        auto [dis,l,r,p,i]=q.top();
        q.pop();

        if(id[p]>i){
            ans.pb(dis);
        }

        if(l<=p-1){
            q.push(node(l,p-1,i));
        }
        if(p+1<=r){
            q.push(node(p+1,r,i));
        }
    }

    for(int x:ans){
        cout<<x<<'\n';
    }

    return 0;
}
```
