好题。

---

先看 $m=n-1$ 的子问题，这是一个经典的选点问题，点按 $l$ 排序，依次把 $r$ 插入一个小根堆里，每次取出堆顶元素即可。

加上最小生成树呢？

kruskal 视角，可以按权值从小到大遍历边，能连就连。非树边就必须在一条路径上的树边都连好时才能加入堆中。我们发现，非树边 $(u,v,l,r)$ 本质上都是一个限制：最小生成树 $u$ 到 $v$ 的路径上，所有的权值都小于 $r$：若某条边比 $r$ 大，最小生成树上一定会包含 $(u,v,l,r)$。所以考虑把 $(u,v)$ 路径上边的右端点都 checkmin 一下。

checkmin 之后，直接朴素贪心，把树边和当前能连的非树边扔堆里就行。这样是一定行的，因为我们保证了一条路径上的树边在堆里优先级都比非树边高，一定在其前面被贪走。

“路径 checkmin”和“维护当前能加入的非树边”都能用线段树合并维护，时间复杂度 $O(n\log n)$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=5e5+7;
const int MAXNODE=N*32;
const int INF=2e9;
int T,n,m,f[N],u[N],v[N],l[N],r[N],c,ans[N];
int head[N],to[N*2],last[N*2],idx,p[N];
int sroot[N],troot[N];
int fa[N],faEdge[N],ord[N],ordtot;
priority_queue<pii > q;
struct EDGE{
    int u,v,l,r;
};
vector<int> d[N];
int lc[MAXNODE],rc[MAXNODE],mn[MAXNODE];
int tot;
inline int newnode(){
    ++tot;
    lc[tot]=rc[tot]=0;
    mn[tot]=INF;
    return tot;
}
inline void initPool(){tot=0;lc[0]=rc[0]=0;mn[0]=INF;}
inline void add(int u,int v){
    ++idx;
    to[idx]=v,last[idx]=head[u],head[u]=idx;
}
int find(int x){
    if(f[x]==x) return x;
    return f[x]=find(f[x]);
}
inline void insert(int i){
    if(l[i]<=c) q.push({-r[i],i});
    else d[l[i]].push_back(i);
}
int insS(int x,int le,int ri,int pos){
    if(!x) x=newnode();
    if(le==ri) return x;
    int mid=(le+ri)>>1;
    if(pos<=mid) lc[x]=insS(lc[x],le,mid,pos);
    else rc[x]=insS(rc[x],mid+1,ri,pos);
    return x;
}
int insT(int x,int le,int ri,int pos,int val){
    if(!x) x=newnode();
    if(le==ri){
        mn[x]=val;
        return x;
    }
    int mid=(le+ri)>>1;
    if(pos<=mid) lc[x]=insT(lc[x],le,mid,pos,val);
    else rc[x]=insT(rc[x],mid+1,ri,pos,val);
    mn[x]=min(mn[lc[x]],mn[rc[x]]);
    return x;
}
int mergeS(int a,int b,int le,int ri){
    if(!a) return b;
    if(!b) return a;
    if(le==ri){
        insert(le);
        return 0;
    }
    int mid=(le+ri)>>1;
    lc[a]=mergeS(lc[a],lc[b],le,mid);
    rc[a]=mergeS(rc[a],rc[b],mid+1,ri);
    return a;
}
int mergeT(int a,int b,int le,int ri){
    if(!a) return b;
    if(!b) return a;
    if(le==ri) return 0;
    int mid=(le+ri)>>1;
    lc[a]=mergeT(lc[a],lc[b],le,mid);
    rc[a]=mergeT(rc[a],rc[b],mid+1,ri);
    mn[a]=min(mn[lc[a]],mn[rc[a]]);
    return a;
}
inline void mergeDSU(int u,int v){
    u=find(u),v=find(v);
    if(u==v) return;
    int root=0;
    if(n<=m) root=mergeS(sroot[u],sroot[v],n,m);
    sroot[u]=0;
    sroot[v]=root;
    f[u]=v;
}
bool check(){
    initPool();
    for(int i=1;i<=n;i++){
        f[i]=i;
        troot[i]=0;
        head[i]=0;
        p[i]=0;
    }
    for(int i=1;i<=idx;i++) to[i]=last[i]=0;
    idx=0;
    if(n<=m){
        for(int i=n;i<=m;i++){
            troot[u[i]]=insT(troot[u[i]],n,m,i,r[i]);
            troot[v[i]]=insT(troot[v[i]],n,m,i,r[i]);
        }
    }
    for(int i=1;i<n;i++){
        if(find(u[i])==find(v[i])) return 0;
        int x=find(u[i]),y=find(v[i]);
        f[x]=y;
        add(u[i],v[i]);
        add(v[i],u[i]);
    }
    ordtot=0;
    int top=0;
    int stk[N];
    stk[++top]=1;
    fa[1]=0;
    faEdge[1]=0;
    while(top){
        int x=stk[top--];
        ord[++ordtot]=x;
        for(int i=head[x];i;i=last[i]){
            int y=to[i];
            if(y==fa[x]) continue;
            fa[y]=x;
            faEdge[y]=(i+1)/2;
            stk[++top]=y;
        }
    }
    for(int i=1;i<=n;i++) p[i]=troot[i];
    for(int i=ordtot;i>=1;i--){
        int x=ord[i];
        if(x==1) continue;
        int y=p[x];
        if(y && mn[y]<INF){
            int e=faEdge[x];
            r[e]=min(r[e],mn[y]-1);
        }
        if(n<=m){
            p[fa[x]]=mergeT(p[fa[x]],y,n,m);
        }else{
            p[fa[x]]=0;
        }
    }
    for(int i=1;i<n;i++) if(l[i]>r[i]) return 0;
    return 1;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>T;
    while(T--){
        cin>>n>>m;
        for(int i=1;i<=m;i++){
            cin>>u[i]>>v[i]>>l[i]>>r[i];
        }
        if(!check()){
            cout<<"NO\n";
            continue;
        }
        initPool();
        for(int i=1;i<=n;i++){
            f[i]=i;
            sroot[i]=0;
        }
        if(n<=m){
            for(int i=n;i<=m;i++){
                sroot[u[i]]=insS(sroot[u[i]],n,m,i);
                sroot[v[i]]=insS(sroot[v[i]],n,m,i);
            }
        }
        for(int i=1;i<n;i++) d[l[i]].push_back(i);
        bool op=1;
        for(c=1;c<=m;c++){
            for(int i=0;i<(int)d[c].size();i++){
                int id=d[c][i];
                q.push({-r[id],id});
            }
            if(q.empty()||-q.top().fi<c){
                op=0;
                break;
            }
            pii tp=q.top();
            q.pop();
            int id=tp.se;
            mergeDSU(u[id],v[id]);
            ans[id]=c;
        }
        if(!op){
            cout<<"NO\n";
        }else{
            cout<<"YES\n";
            for(int i=1;i<=m;i++) cout<<ans[i]<<" ";
            cout<<'\n';
        }
        for(int i=1;i<=n;i++) f[i]=sroot[i]=0;
        for(int i=1;i<=m;i++) d[i].clear();
        while(!q.empty()) q.pop();
    }
    return 0;
}
```
:::
