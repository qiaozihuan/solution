今天模拟赛 T3，竟然没有题解，来写一发。

首先发现只要会写 checker 就快赢了，只需要不断把不合法的劈成两半，想办法优化下复杂度就行了。

思考怎么找到一个不可分割的合法联通块，因为合法性除了联通之外只和点数相关，所以搞一个 dfs 生成树试试。

先思考树的做法，发现只需要从叶子节点向上走，一旦子树合法就删掉成为一个答案块，因为大小是偶数所以不改变祖先节点的奇偶，没有后效性，删就好了。容易证明这样是对的。

拓展到一般情况，发现唯一区别是在子树大小是奇数的时候你可以选择留下部分子树，让它们连去返祖边，来尝试调整集合大小。只要能分割肯定要分割，但是这里需要选择带走多少子树。思考一下发现带走多少都无所谓，反正不管留不留下，剩下的图肯定满足输入的条件，可以构造合法解，只要保证带走的部分是不可分割的就行。不管带走多少，只要合法就是不可分割的，因为能分割的已经在对子树 dfs 时处理掉了，调整奇偶性之后随便带走一些，再把剩下的连到返祖边上。连更深的返祖边一定不劣，所以连到那就行。

时间比较宽裕，代码使用了 set + 启发式合并维护返祖边能到达的点集。

```cpp
#include<iostream>
#include<vector>
#include<set>
#define endl '\n'
#define eb emplace_back
using namespace std;

const int MAXN=1e5+10;

int n,m,fa[MAXN],dfn[MAXN],id[MAXN],dcnt;
vector<int> e[MAXN],son[MAXN],nw[MAXN],mu[MAXN],ans[MAXN];
set<int> s[MAXN];
bool siz[MAXN];

int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}

void merge(set<int> &s1,set<int> &s2){
    if(s1.size()<s2.size()) swap(s1,s2);
    for(int i:s2) s1.insert(i);
    return;
}

void dfs1(int u,int f){
    fa[u]=f;dfn[u]=++dcnt;id[dfn[u]]=u;
    for(int v:e[u]){
        if(!dfn[v]) dfs1(v,u),son[u].eb(v);
        else if(v^f) s[u].insert(dfn[v]);
    }
    return;
}

bool dfs(int u){
    siz[u]=1;
    for(int v:son[u]) if(!dfs(v)){
        if(!s[v].size()||*s[v].begin()>=dfn[u]) mu[u].push_back(v);
        else nw[u].push_back(v);
    }
    for(int v:mu[u]) siz[u]^=siz[v];
    if(!siz[u]){
        fa[u]=u;
        for(int x:nw[u]){
            auto it=s[x].lower_bound(dfn[u]);
            it--;
            fa[x]=id[*it];
            if(it==s[x].begin()) mu[id[*it]].eb(x);
            else nw[id[*it]].eb(x);
        }
        return 1;
    }
    if(siz[u]&&nw[u].size()){
        int v=*nw[u].begin();
        nw[u].erase(nw[u].begin());
        fa[u]=u;
        for(int x:nw[u]){
            auto it=s[x].lower_bound(dfn[u]);
            it--;
            fa[x]=id[*it];
            if(it==s[x].begin()) mu[id[*it]].eb(x);
            else nw[id[*it]].eb(x);
        }
        return 1;
    }
    for(int v:mu[u]) merge(s[u],s[v]);
    return 0;
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1,u,v;i<=m;i++) cin>>u>>v,e[u+1].eb(v+1),e[v+1].eb(u+1);
    dfs1(1,0);
    dfs(1);
    for(int i=1;i<=n;i++) ans[find(i)].eb(i);
    int cnt=0;
    for(int i=1;i<=n;i++) if(fa[i]==i) cnt++;
    cout<<cnt<<endl;
    for(int i=1;i<=n;i++) if(fa[i]==i){
        cout<<ans[i].size()<<' ';
        for(int u:ans[i]) cout<<u-1<<' ';
        cout<<endl;
    }
    return 0;
}
```
