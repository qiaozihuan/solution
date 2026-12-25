## 思路：

众所周知，部分分具有提示性，于是我们先思考 $K=0$ 的情况，此时只有给定的有向边，我们把它们连起来，于是就会形成一个内向树森林。

先判断一些明显无解的情况：内向树的特点是连通，无环，除了根节点出度为 $0$ 以外，其他点的出度都为 $1$。于是如果出现一个点出度 $\ge 2$ 明显无解，出现有向环也明显无解。

那么此时容易想到随便找一棵内向树为总根，让其它树的根连到这个树的根上就行了。

那么我们把它扩展一下，便可以把每个内向树缩到根节点。但是现在新增了一些不允许建边的限制，怎么办呢？

我们需要想到再维护一个未接入当前总树的树的集合 $unconnected$，然后遍历那些尚未接入总树的内向树及其子节点，对于每个子节点遍历 $unconnected$，如果可以接到这个节点上就直接接入，同时将该树踢出 $unconnected$，记录答案（这一定是可以的），直到 $unconnected$ 大小为 $1$（即只剩一棵总树），但是此时接入别的树的那些树因为已经接入了总树，其子节点便不会被遍历了，那怎么办呢？

我们把 DFS 用栈维护，如果遇到一个新接入本树的树，便将其加入栈中就好了。复杂度是均摊的，每棵树恰好遍历一遍，每个子节点恰好遍历一遍，复杂度 $\Omicron(N+M+K)$。

## 代码：

实现真的有点烦啊啊啊

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long

const int MaxN=3e5+5;

int n,m,K,num,id;
int dsu[MaxN];//dsu负责查找所在树树根
bool isroot[MaxN];//是否是树根
vector <int> G[MaxN],E[MaxN];//原图，反图
set <int> unconnected;//尚未接入的树根编号
bool conned[MaxN];
unordered_map <int,bool> banned[MaxN];
vector <pair<int,int> > ans;//记录答案

bool tmp[MaxN],vis[MaxN];
bool flag=0;

inline int find(int x){
    if(dsu[x]==x) return x;
    return dsu[x]=find(dsu[x]);
}
inline void Dfs(int u){//这里DFS判断有无解
    tmp[u]=1;
    for(int v:G[u]){
        if(tmp[v]){
            flag=0;
            return ;
        }
        Dfs(v);
    }
    vis[u]=1;
    tmp[u]=0;
    return ;
}
inline void Solve(int st){
    stack <int> s;
    s.push(st);
    while(s.size()){
        int u=s.top();s.pop();
        for(set<int>::iterator it=unconnected.begin();it!=unconnected.end();){
            int cur=*it;
            if(banned[cur][u]==0 and cur!=find(u) and cur!=st/*确保无环*/){
                it=unconnected.erase(it);
                conned[cur]=1;
                ans.push_back({cur,u});//这里合并时候连的就是正确的连边
                s.push(cur);
            }
            else it++;
        }
        for(int v:E[u]) s.push(v);
    }
    return ;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>K;
    for(int i=0;i<n;i++) dsu[i]=i;
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        G[u].push_back(v);
        E[v].push_back(u);
        dsu[find(u)]=find(v);
    }
    for(int i=0;i<n;i++){//判断是否有解
        if(G[i].size()>=2) goto Failed;
        if(vis[i]==0){
            flag=1,Dfs(i);
            if(flag==0) goto Failed;
        }
    }
    for(int i=1,u,v;i<=K;i++){
        cin>>u>>v;
        banned[u][v]=1;
    }
    for(int i=0;i<n;i++) if(G[i].size()==0) isroot[i]=1;//出度为0的是树根，一棵树缩成一个点
    for(int i=0;i<n;i++) if(isroot[i]) unconnected.insert(i);
    for(int i=0;i<n;i++) for(int j:G[i]) ans.push_back({i,j});//这些边是一定要选的
    for(int i=0;i<n;i++) if(isroot[i] and conned[i]==0) Solve(i);
    if(unconnected.size()==1){//最后缩到只剩一棵树
        for(pair<int,int> cur:ans) cout<<cur.first<<" "<<cur.second<<endl;
        return 0;
    }
    Failed:;
    cout<<"NO"<<endl;
    return 0;
}
```
