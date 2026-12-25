处理单个询问 $l, r$：对于可能贡献到答案的点，其子树中编号在区间 $[l, r]$ 内的点的个数不小于 $k$。

加入点 $u$ 时，可能变得满足上述条件的点 $v$ 必然是 $u$ 的祖先，且为了使答案更优，必定取深度最大的点 $v$。这可以通过树剖和树状数组 $O(\log^2 n)$ 地求出。

删除不好做，使用回滚莫队避免删除，时间复杂度 $O(n \sqrt n \log^2 n)$，不能通过。

看到官方题解的一种树剖方式：从根节点开始 dfs，设当前节点为 $u$，先递归 $u$ 的重儿子，再递归 $u$ 的轻儿子，最后给点 $u$ 的 dfn 序标号。

设 $\operatorname{L}_u$ 表示 $u$ 子树内最小的 dfn 序，这种树剖有如下性质：

1. 子树的 dfn 序仍为一段区间 $[\operatorname{L}_u, \operatorname{dfn}_u]$；
2. 重链上各点的 $\operatorname{L}$ 相同；
3. 重链上各点的子树的 dfn 序是链顶子树的 dfn 序的前缀。

因此，$O(\log n)$ 地跳重链找到满足条件的链顶点 $u$ 后，由于深度最大的点 $v$ 与点 $u$ 在同一重链内，可以二分点 $v$ 子树的 dfn 序区间的右端点，找到 $\operatorname{dfn}_v$ 最大的点 $v$，使得 dfn 序在区间 $[\operatorname{L}_u, \operatorname{dfn}_v]$ 中的点里，编号在 $[l, r]$ 内的点的个数小于 $k$。如果这个个数恰为 $k - 1$，那么 dfn 序为 $\operatorname{dfn}_v + 1$ 的点 $v_0$ 即满足条件。注意 $v_0$ 可能不在重链上，需要将其跳到重链上。

使用树状数组倍增进行二分，时间复杂度 $O(n \sqrt n \log n)$，可以通过。

```cpp
#include<iostream>
#include<algorithm>
#include<vector>

using namespace std;

const int block_size=320;

int n,q,k;
int b[100005];
int lb[100005];
int rb[100005];
vector<int>vec[100005];

int f[100005];
int dep[100005];
int siz[100005];
int son[100005];
int top[100005];
int val[100005];
int dfn[100005],dfn_clock;
int nfd[100005];
int L[100005];
static inline void dfs(int u,int fa){
    f[u]=fa;
    dep[u]=dep[fa]+1;
    siz[u]=1;
    for(auto v:vec[u]){
        if(v==fa)
            continue;
        dfs(v,u);
        siz[u]+=siz[v];
        if(siz[v]>siz[son[u]])
            son[u]=v;
    }
}
static inline void dfs(int u){
    if(!son[u]){
        L[u]=dfn[u]=++dfn_clock;
        nfd[dfn_clock]=u;
        return;
    }
    top[son[u]]=top[u];
    dfs(son[u]);
    L[u]=L[son[u]];
    for(auto v:vec[u]){
        if(v==f[u]||v==son[u])
            continue;
        top[v]=v;
        dfs(v);
    }
    dfn[u]=++dfn_clock;
    nfd[dfn_clock]=u;
}

struct node{
    int l,r,id;
    friend inline bool operator<(const node &x,const node &y){
        return b[x.l]==b[y.l]?x.r<y.r:b[x.l]<b[y.l];
    }
}qs[100005];

int c[100005];
static inline int lowbit(int x){return x&(-x);}
static inline void add(int x,int w){
    while(x<=n){
        c[x]+=w;
        x+=lowbit(x);
    }
}
static inline int query(int x){
    int ret=0;
    while(x){
        ret+=c[x];
        x-=lowbit(x);
    }
    return ret;
}

int ret;
static inline void update(int x){
    int u=0;
    while(x){
        if(++val[top[x]]>=k&&!u)
            u=top[x];
        x=f[top[x]];
    }
    if(!u)
        return;
    int w=-query(L[u]-1);
    for(int i=17;~i;--i){
        int nxt=x|(1<<i);
        if(nxt<dfn[u]&&w+c[nxt]<k){
            w+=c[nxt];
            x=nxt;
        }
    }
    x=nfd[x+1];
    if(w+1==k){
        while(top[x]!=u)
            x=f[top[x]];
        if(dep[x]>ret)
            ret=dep[x];
    }
}
static inline void remove(int x){
    while(x){
        --val[top[x]];
        x=f[top[x]];
    }
}

int ans[100005];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>q>>k;
    for(int i=1;i<=n;++i){
        b[i]=(i-1)/block_size+1;
        rb[b[i]]=i;
    }
    for(int i=1;i<=b[n];++i)
        lb[i]=rb[i-1]+1;
    for(int i=1;i<n;++i){
        int u,v;
        cin>>u>>v;
        vec[u].push_back(v);
        vec[v].push_back(u);
    }
    dfs(1,0);
    top[1]=1;
    dfs(1);
    for(int i=1;i<=q;++i){
        cin>>qs[i].l>>qs[i].r;
        qs[i].id=i;
    }
    sort(qs+1,qs+q+1);
    int curl=1,curr=0,las=0;
    for(int _=1;_<=q;++_){
        int l=qs[_].l,r=qs[_].r;
        if(b[l]!=las){
            for(int i=1;i<=n;++i){
                c[i]=0;
                val[i]=0;
            }
            las=b[l];
            curr=rb[b[l]];
            ret=0;
            curl=curr+1;
        }
        if(b[l]==b[r]){
            for(int i=l;i<=r;++i){
                add(dfn[i],1);
                update(i);
            }
            ans[qs[_].id]=ret;
            for(int i=l;i<=r;++i){
                add(dfn[i],-1);
                remove(i);
            }
            ret=0;
        }else{
            while(curr<r){
                add(dfn[++curr],1);
                update(curr);
            }
            int o=curl,oret=ret;
            while(curl>l){
                add(dfn[--curl],1);
                update(curl);
            }
            ans[qs[_].id]=ret;
            ret=oret;
            while(curl<o){
                add(dfn[curl],-1);
                remove(curl++);
            }
        }
    }
    for(int i=1;i<=q;++i)
        cout<<ans[i]<<'\n';
    return 0;
}
```
