不会 $O(n+m)$ 找环但是过了，点击输入文字。

首先找一组完美匹配出来，然后考虑调整，套路地给匹配边和非匹配边不同的方向，能找出一个经过了奇数条黑色边的简单环就胜利。

考虑把简单环限制去掉，随便找一个经过了奇数题条黑色边的环一定可以拆成若干环，而这些环中一定有经过了奇数条黑色边的简单环，故找出最短的经过了奇数条黑色边的简单环即可。

考虑对于每一组 $(u,v,ty)$ 表示存在从 $u \to v$ 经过的黑色边数目奇偶性为 $ty$ 的路径去 BFS 就是 $O(n^3)$，搜索到的第一条行如 $(x,x,1)$ 的路径就是答案。常数非常大不可能过所以考虑用 bitset 做压位 BFS，时间复杂度 $O(\frac{n^3}{w})$，可以轻松通过。

下面的代码其实瓶颈是二分图最大匹配，但是这个是容易优化的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e3+114;
int col[maxn*maxn];
int x[maxn*maxn],y[maxn*maxn];
int vis[maxn*maxn];
int milmon[maxn*maxn];
vector<int> E[maxn];//id
int ID[maxn][maxn][2];
int match[maxn];
int dp[maxn][maxn][2];
bitset<maxn> bit[2][maxn];
bitset<maxn> e[2][maxn];
int lst[maxn][maxn][2];
int n,m;
int tim[maxn];
bool hungary(int u){
    if(tim[u]==1) return false;
    tim[u]=1;
    for(int id:E[u]){
        if(match[y[id]]==0){
            match[y[id]]=match[u]=id;
            return true;
        }else if(hungary(x[match[y[id]]])==true){
            match[y[id]]=match[u]=id;
            return true;
        }
    }
    return false;
}
void work(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>x[i]>>y[i]>>col[i];
        E[x[i]].push_back(i);
        E[y[i]].push_back(i);
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=2*n;j++) tim[j]=0;
        if(hungary(i)==false){
            cout<<"-1\n";
            return ;
        }
    }
    int cnt=0;
    for(int i=1;i<=n;i++){
        cnt+=col[match[i]];
        vis[match[i]]=1;
    }
    if(cnt%2==0){
        for(int i=1;i<=n;i++){
            cout<<match[i]<<" ";
        }
        cout<<"\n";
        return ;
    }
    for(int i=1;i<=m;i++){
        if(vis[i]==0) ID[x[i]][y[i]][col[i]]=i,e[col[i]][x[i]][y[i]]=1;
        else ID[y[i]][x[i]][col[i]]=i,e[col[i]][y[i]][x[i]]=1;
    }
    queue< pair< pair<int,int>,int > > Q;
    for(int ty=0;ty<2;ty++)
        for(int i=1;i<=2*n;i++) bit[ty][i].set();
    for(int i=1;i<=2*n;i++) Q.push({{i,i},0}),dp[i][i][0]=1,bit[0][i][i]=0;
    while(Q.size()>0){
        int u=Q.front().first.first,v=Q.front().first.second,ty=Q.front().second;
        Q.pop();
        if(u==v&&ty==1){
            while(lst[u][v][ty]>0){
                int id=lst[u][v][ty];
                vis[id]^=1;
                v=(x[id]==v?y[id]:x[id]);
                ty^=col[id];
            }           
            for(int j=1;j<=m;j++){
                if(vis[j]==1) cout<<j<<" ";
            }
            cout<<"\n";
            return ;
        }
        while(1){
            int i=(e[0][v]&bit[ty][u])._Find_first();
            if(i<=2*n){
                dp[u][i][ty]=1;
                bit[ty][u][i]=0;
                lst[u][i][ty]=ID[v][i][0];
                Q.push({{u,i},ty});
                continue;
            }
            i=(e[1][v]&bit[ty^1][u])._Find_first();
            if(i<=2*n){
                dp[u][i][ty^1]=1;
                bit[ty^1][u][i]=0;
                lst[u][i][ty^1]=ID[v][i][1];
                Q.push({{u,i},ty^1});
                continue;
            }
            break;
        }
    }
    cout<<"-1\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--){
        work();
        for(int i=1;i<=2*n;i++){
            E[i].clear();
            for(int k=0;k<2;k++) e[k][i].reset(),bit[k][i].reset();
            match[i]=0;
            for(int j=1;j<=2*n;j++){
                for(int k=0;k<2;k++) ID[i][j][k]=dp[i][j][k]=lst[i][j][k]=0;
            }
        }
        for(int i=1;i<=m;i++) col[i]=x[i]=y[i]=vis[i]=0;
    }
    return 0;
}
```
