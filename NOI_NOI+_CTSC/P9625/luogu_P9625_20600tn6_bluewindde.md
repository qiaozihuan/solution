上一篇题解讲得很好，这里只做补充。

### 题意

给一张 $n$ 个点，$m$ 条边的无向图，找到一棵每个顶点度数都不大于 $\frac{n}{2}$ 的生成树。

### 解法

首先证明一个引理：一颗节点个数为 $n$ 的生成树上只有至多一个节点的度数会大于 $\frac{n}{2}$。运用反证法：对于一颗有 $n$ 个点的生成树，若存在 $2$ 个点度数大于 $\frac{n}{2}$，这 $2$ 个点的度数之和一定大于 $n$。因为整棵树的度数之和为 $2n-2$，所以其余 $n-2$ 个点的度数之和一定小于 $n-2$（当这两个点直接相连时，这个值为 $n-1$），即这 $n-2$ 个点中会存在度数为 $0$ 的点，而树上每个节点的最小度数为 $1$，产生矛盾。

随便搜一颗生成树 $T$，若 $T$ 存在一个度数大于 $\frac{n}{2}$ 的点 $u$（根据引理，这样的点最多只有一个），将点 $u$ 设为根。遍历不在树 $T$ 的边 $(x,y)$，若树 $T$ 加上这条边后形成的环内包含点 $u$，则删去点 $u$ 与相邻的、在环内的且度数最大的点 $v$ 之间的边（为了不让点 $v$ 度数不符合要求）。如果遍历完成后点 $u$ 的度数仍不符合要求，输出无解，否则输出答案。

本题坑点不少，注意处理细节。

```cpp
#include <iostream>
#include <vector>
using namespace std;

int T,n,m;

// 存两次边，适应不同情况
struct node {
    int u,v,id;
    node() {}
    node(int _u,int _v,int _id):u(_u),v(_v),id(_id) {}
} e[200005];
vector<node> vec[200005];
int deg[200005];
bool vis[200005];

int f[200005];
static inline int find(int x) {
    if(f[x]==x) return x;
    return f[x]=find(f[x]);
}

int dep[200005];
int to[200005];
static inline void dfs(int u,int fa,int t) {
    f[u]=t;
    dep[u]=dep[fa]+1;
    for(auto edge:vec[u]) {
        int v=edge.v;
        if(v==fa) continue;
        dfs(v,u,t);
    }
}

static inline void print() {
    for(int i=1;i<=m;++i) {
        if(vis[i]) {
            cout<<e[i].u<<" "<<e[i].v<<endl;
        }
    }
}

signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>T;
    while(T--) {
        cin>>n>>m;
        for(int i=0;i<=n;++i) {
            vec[i].clear();
            deg[i]=0;
            f[i]=i;
        }
        for(int i=1;i<=m;++i) {
            vis[i]=false;
        }
        for(int i=1;i<=m;++i) { // 一边读入一边建树 用并查集判断是否已经经过这个点
            int u,v;
            cin>>u>>v;
            e[i]=node(u,v,i);
            int uu=find(u);
            int vv=find(v);
            if(uu==vv) continue;
            vec[u].push_back(node(u,v,i));
            vec[v].push_back(node(v,u,i));
            f[vv]=uu;
            ++deg[u];
            ++deg[v];
            vis[i]=true;
        }
        int maxi=0;
        for(int i=1;i<=n;++i) {
            if(deg[i]>deg[maxi]) {
                maxi=i;
            }
        }
        if(n==3) {
            cout<<"No"<<endl;
            continue;
        }
        if(deg[maxi]<=n>>1) {
            cout<<"Yes"<<endl;
            print();
            continue;
        }
        f[maxi]=maxi; // 换根
        dep[maxi]=0;
        for(auto edge:vec[maxi]) {
            int v=edge.v;
            to[v]=edge.id;
            dfs(v,maxi,v);
        }
        for(int i=1;i<=m;++i) {
            int u=e[i].u;
            int v=e[i].v;
            if(u==maxi||v==maxi) continue;
            int uu=find(u);
            int vv=find(v);
            if(uu==vv) continue;
            if(dep[u]<dep[v]) {
                swap(u,v);
                swap(uu,vv);
            }
            if(dep[v]==1&&deg[u]>deg[v]) {
                swap(u,v);
                swap(uu,vv);
            }
            ++deg[u];
            ++deg[v];
            --deg[maxi];
            --deg[vv];
            vis[e[i].id]=true;
            vis[to[vv]]=false;
            f[vv]=uu;
            if(deg[maxi]<=n>>1) break;
        }
        if(deg[maxi]<=n>>1) {
            cout<<"Yes"<<endl;
            print();
        }
        else {
            cout<<"No"<<endl;
        }
    }
    return 0;
}
```
