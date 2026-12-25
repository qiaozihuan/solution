我的教练写了这道题的题解，What should I Do？

当然是再写一篇。

题目中给出了一张有向图，其中一个点 $r$ 可以到达每一个点。这个性质代表这张图缩点之后是一棵以 $r$ 所在强连通分量为根的有根树。

那么第一个问题迎刃而解，直接缩点后 DFS 统计答案即可。

对于第二个问题，观察条件：“从而使得对于任意一对节点 $p$ 和 $q$，只有一条路径可以从 $p$ 到达节点 $q$，反之亦然”。也就是说 $p$ 和 $q$ 在且仅在一个环中，可以得出**每条边在且仅在一个环中**。

那么对于强连通分量，其中的所有边都已经处在一个环当中，未来建新的边不可以经过这个强连通分量，我们把这个强连通分量的边全部断开，代表我们不需要给这些边组成新的环。

最后断完边之后一定是一张森林，对于每棵树来说，我们要使其中所有边处在一个新的环当中。这是一个比较经典的问题，我们建一条从孩子指向祖宗的边，其两端的点之间的路径会和这条边组成一个新的环，也就是覆盖了一条从孩子到祖宗的路径。采用类似于树链剖分的方式即可。

于是我们解决了这两个问题，下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#define int long long
#define PII pair<int,int>
using namespace std;
int n,m,rot,dfn[100005],low[100005],ins[100005],stk[100005],tot,top,cnt,rt[100005],son[100005],siz[100005],bl[100005],vis[100005];
vector<int>s[100005],g[100005];
vector<PII>ans;
void tarjan(int x,int fa){
	dfn[x]=low[x]=++tot;stk[++top]=x,ins[x]=1;
	for(int i=0;i<s[x].size();i++){
		int y=s[x][i];
		if(!dfn[y]){
			tarjan(y,x);
			low[x]=min(low[x],low[y]);	
		}else if(ins[y]) low[x]=min(low[x],dfn[y]);
	}
	if(low[x]==dfn[x]){
		int y;cnt++;
		do{
			y=stk[top],top--;
			bl[y]=cnt;ins[y]=0;siz[cnt]++;
		}while(y!=x);
	}
}
void getans(int x,int fa){
    vis[x]=1;
    for(int i=0;i<g[x].size();i++){
        int y=g[x][i];
        if(vis[y]) continue;
        getans(y,x);siz[x]+=siz[y];
    }
}
void dfs(int x,int fa,int tp){
    vis[x]=1;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(vis[y]) continue;
        if(bl[y]==bl[x]) dfs(y,x,y);
        else{
            if(!son[x]) son[x]=y,dfs(y,x,tp);
            else dfs(y,x,x);
        }
    }
    if(!son[x]&&x!=tp) ans.push_back({x,tp});
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>m>>rot;
    for(int i=1;i<=m;i++){
        int x,y;cin>>x>>y;
        s[x].push_back(y);
    }
    tarjan(rot,0);
    for(int i=1;i<=n;i++){
        for(int j=0;j<s[i].size();j++){
            int y=s[i][j];
            if(bl[y]!=bl[i]) g[bl[i]].push_back(bl[y]);
        }
    }
    getans(bl[rot],0);
    for(int i=1;i<=n;i++) cout<<siz[bl[i]]<<' ';
    cout<<endl;
    for(int i=1;i<=n;i++) vis[i]=0;
    dfs(rot,0,rot);
    cout<<ans.size()<<endl;
    for(int i=0;i<ans.size();i++) cout<<ans[i].first<<' '<<ans[i].second<<endl;
    return 0;
}
```
