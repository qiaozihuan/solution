## 题目简述
给你一个 $n \times m$ 大小的地图，有若干起点，你不知道从哪个起点出发，问最优策略下最少拿几个金币。
## 部分分 & 思路
### Sub1 & Sub3
因为 $S=1$，可以确定起点是哪个，直接 bfs。
### Sub 2
地图是一根细条，对于无法到达两端的每个点确定其最多向左向右走多少，取最小值，两端单独计算。
### Sub 5
感觉是子集划分的状压状物，没想。
### 正解
记一个点视野内所有空地、障碍、金币的分布为这个点的状态，此处使用”哈希“记录状态。\
若两个起点可以被分辨，则存在一个位移的过程，使得经过的所有点都可以到达且安全，且两终点的状态不同。\
考虑直接进行 bfs，记录位移而非坐标，如果在有两个点在相同的位移下可以被分辨，则将现在的点集 $V$ 分成若干部分，每部分的终点的状态相同，并对每个小的集合分别 bfs。\
每次划分最少分出去 $1$ 个点，最多分 $S$ 次，单次 bfs 至多 $O(nmS)$，总共 $O(nmS^2)$，实现得好则严重卡不满，部分细节可能有些棘手。\
目前最优解应该还是 $O(nmS^2)$ 的。\
~~似乎没有紫。~~
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ll;
const int fx[]={1,0,-1,0},fy[]={0,1,0,-1};
const int N=405;
char mp[N][N];
bool vis[N<<1][N<<1];
int n,m,ans;
struct nd{
    int dx,dy;
}u;
int f(char c){
    if(c=='#')return 1;
    if(c=='o')return 2;
    if(c=='.'||c=='S'||c=='X')return 3;
    return 0;
}
ll ha(int x,int y){
    ll ha=0;
    ha=(ha<<2)+f(mp[x-1][y-1]);
    ha=(ha<<2)+f(mp[x-1][y]);
    ha=(ha<<2)+f(mp[x-1][y+1]);
    ha=(ha<<2)+f(mp[x][y-1]);
    ha=(ha<<2)+f(mp[x][y]);
    ha=(ha<<2)+f(mp[x][y+1]);
    ha=(ha<<2)+f(mp[x+1][y-1]);
    ha=(ha<<2)+f(mp[x+1][y]);
    ha=(ha<<2)+f(mp[x+1][y+1]);
    return ha;
}
ll H[N][N];
queue<nd>q;
vector<nd>s,vsd;
void bfs(vector<nd>& v){
    if(v.empty())return;
    //
    for(auto [x,y]:vsd){
        vis[x+n][y+m]=0;
    }
    vsd.clear();
    while(!q.empty())q.pop();
    //
    q.push({0,0});
    vis[n][m]=1;
    vsd.push_back({0,0});
    ll h=0;
    int hs;
    while(!q.empty()){
        u=q.front();
        q.pop();
        h=hs=0;
        //
        for(auto [x,y]:v){
            if(!hs){
                h=H[x+u.dx][y+u.dy];
                hs=1;
            }else if(h!=H[x+u.dx][y+u.dy]){
                hs=2;
            }
        }
        if(hs>1){
            map<ll,vector<nd> >ck;
            for(auto [x,y]:v){
                ck[H[x+u.dx][y+u.dy]].push_back({x,y});
            }
            for(auto [x,v]:ck){
                bfs(v);
            }
            return;
        }
        //
        for(int i=0,tx,ty;i<4;i++){
            tx=u.dx+fx[i];
            ty=u.dy+fy[i];
            if(vis[tx+n][ty+m])continue;
            bool ok=1;
            for(auto [x,y]:v){
                if(mp[x+tx][y+ty]=='#'||mp[x+tx][y+ty]=='X'){
                    ok=0;//can or not
                    break;
                }
            }
            if(ok){
                vis[tx+n][ty+m]=1;
                q.push({tx,ty});
                vsd.push_back({tx,ty});
            }
        }
    }
    for(auto[x,y]:v){
        int sl=0;
        for(auto[dx,dy]:vsd){
            sl+=(mp[x+dx][y+dy]=='o');
        }
        ans=min(ans,sl);
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>mp[i][j];
            if(mp[i][j]=='S')s.push_back({i,j});
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            H[i][j]=ha(i,j);
        }
    }
    ans=1e9;
    bfs(s);
    cout<<ans<<'\n';
    return 0;
}
/*
(i-mx)*m+(j-my)
*/
/*
3 7
#######
#Soooo#
#######

3 8
########
#SoXooS#
########

*/

```
