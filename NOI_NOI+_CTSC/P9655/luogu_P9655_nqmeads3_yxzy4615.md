~~又是线性，这场线性场。~~

首先，可以找到一种合法的 $S$ 的刻画方案，定义每个点 $i$ 向上可以找到的第一个满足其完成括号匹配的节点记为 $f_i$，父亲记为 $fa_i$。

那么对于一个合法的根 $u$ 和叶子 $v$，必然可以用 $v \rightarrow f_v \rightarrow fa_{f_v} \rightarrow \dots \rightarrow f_x=u$ 的路径刻画。

于是就可以将这种边连起记为一个点集，问题转化为对于节点互不相同且总数 $\leq n$ 的 $k$ 个点集，每个点集的权值定义为包含其所有节点的最小连通块点数，求最大的点集权值。这个是虚树的经典运用之一，但由于节点互不相同，排序部分可以使用桶排，LCA部分使用 $O(n)-O(1)$ 的~~四毛子等~~算法即可做到线性复杂度。

具体细节可以参照代码，由于笔者水平太菜，实现的是树剖（时间复杂度 $O(n\log n)$）。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
int n,d[N],fa[N],sz[N],zs[N],top[N],dfn[N],ct;
char a[N];
vector<int>to[N],sr[N],tp;
void dfs(int x,int fat){
    dfn[++ct]=x;//桶排
    fa[x]=fat,d[x]=d[fat]+1;sz[x]=1;
    for(int y:to[x]) if(y^fat){
        dfs(y,x);sz[x]+=sz[y];
        if(sz[y]>sz[zs[x]]) zs[x]=y;
    }
}
void dfs2(int x,int t){//剖
    top[x]=t;if(zs[x]) dfs2(zs[x],t);
    for(int y:to[x]) if(y!=zs[x]&&y!=fa[x]) dfs2(y,y);
}
int lca(int x,int y){
    while(top[x]^top[y]){
        if(d[top[x]]<d[top[y]]) swap(x,y);
        x=fa[top[x]];
    }return d[x]<d[y]?x:y;
}
int stk[N],T,f[N];
void dfs3(int x){//树上模拟栈+撤销求f
    if(a[x]=='(') stk[++T]=x;
    else if(T) f[x]=stk[T],T--;
    for(int y:to[x]){
        if(y==fa[x]) continue;
        dfs3(y);
    }
    if(a[x]=='(') T--;
    else if(f[x]) stk[++T]=f[x];
}
int ans,s[N],v[N],pr[N];
void dfs4(int x){v[x]=ct;for(int y:sr[x]) dfs4(y);}//标记相同点集
int main(){
    ios::sync_with_stdio(0);
    cin>>n>>a+1;
    for(int i=1,x,y;i<n;i++) cin>>x>>y,to[x].emplace_back(y),to[y].emplace_back(x);
    dfs(1,0),dfs2(1,1),dfs3(1);
    for(int i=1;i<=n;i++){
        if(f[i]==0) continue;
        sr[f[i]].emplace_back(i);
    }// x -> f_x
    for(int i=1;i<=n;i++)
        if(!f[i]&&f[fa[i]]&&sr[i].size()) sr[fa[i]].emplace_back(i); //x ->fa_x
    ct=0;for(int i=1;i<=n;i++){
        if(v[i]||!sr[i].size()||f[i]||f[fa[i]]) continue;
        ct++;dfs4(i);
    }
    for(int i=1,x;i<=n;i++){
        x=dfn[i];if(!v[x]) continue;
        if(pr[v[x]]) s[v[x]]+=d[x]-d[lca(x,pr[v[x]])];
        else s[v[x]]=1;
        pr[v[x]]=x;
    }
    for(int i=1;i<=ct;i++) ans=max(ans,s[i]);
    cout<<ans<<endl;
    return 0;
}
```
