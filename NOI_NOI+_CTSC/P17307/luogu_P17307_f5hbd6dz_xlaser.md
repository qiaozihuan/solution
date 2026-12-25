好厉害的题。

首先跳 $k$ 个点相当于连续地走 $k$ 个点然后落一次脚。假设现在走到了一个点还剩 $x$ 次可以走的次数，那么有两种情况。

- 朝着终点走。
- 走到离自己最近的白点再走回来。

感性理解一下，这样一定是最优的。所以先跑一遍多源 BFS 算出每个点离最近白点的距离，每走到一个点看看剩余步数够不够走到一个白点再走回来。如果够就把 $x$ 和 $k-x$ 取最大。

:::success[代码]
```cpp
#include <iostream>
#include <queue>
#include <cstring>
#include <vector>
using namespace std;

int T,n,k;
string s;
queue<int> q;
int dis[500010];
vector<int> edge[500010];
int ans[500010];

void bfs(){
    memset(dis,0x3f,sizeof(dis));
    for(int i=1;i<=n;i++){
        if(s[i]=='1'){
            q.push(i);
            dis[i]=0;
        }
    }
    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(int v:edge[u]){
            if(dis[v]>dis[u]+1){
                dis[v]=dis[u]+1;
                q.push(v);
            }
        }
    }
}

void dfs(int p,int fa,int x,int s){
    if(x>=dis[p]){
        x=max(x,k-dis[p]);
    }
    ans[p]=s;
    if(x==0){
        x=k;
        s++;
    }
    for(int v:edge[p]){
        if(v==fa){
            continue;
        }
        dfs(v,p,x-1,s);
    }
}

int main(){
    cin>>T;
    while(T--){
        cin>>n>>k>>s;
        s=' '+s;
        for(int i=1;i<=n;i++){
            edge[i].clear();
        }
        for(int i=1;i<n;i++){
            int u,v;
            cin>>u>>v;
            edge[u].push_back(v);
            edge[v].push_back(u);
        }
        bfs();
        dfs(1,0,k,0);
        for(int i=2;i<=n;i++){
            cout<<ans[i]+(s[i]=='0')<<' ';
        }
        cout<<'\n';
    }
    return 0;
}
```
:::
