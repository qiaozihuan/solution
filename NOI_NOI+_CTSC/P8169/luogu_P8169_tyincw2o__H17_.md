## 前言

模拟赛的时候被 T2 狙杀了，导致这个题只能随便拼个部分分，现在看好像不太难。

## 题目分析

考虑一开始我们不知道我们的起点是哪里，所以我们走的路径必须满足所有可能的起点的限制。如果我们某个时刻发现对于若干组可能的起点，此时视野不一样了，那么我们就要把原有的起点划分成一些子集，重新做这个操作。

具体地，对于当前可能的起点点集一起 BFS。由于路径一致，我们只维护相对位置 $(x,y)$，表示对于起点 $(x_0,y_0)$ 现在走到 $(x_0+x,y_0+y)$ 了。每次判断当前是否所有点视野相同，如果不同立刻划分成两个新集合重新递归。接下来判断四个方向是否有所有点都可以走的，然后走就行了。如果有金币记得累加（显然由于视野一致，肯定所有都有金币或者都没有）。

注意到判断视野需要判断是否某个位置所有点都是金币、墙，走路需要判断是否某个位置所有点一个陷阱、墙都没有。注意到 $s\le 60$，直接状压信息即可，这些信息都可以 $O(nms)$ 预处理。判断可以利用位运算，单次 BFS 复杂度是 $O(nm)$。

考虑每次递归调用 BFS 是再把可能的起点集合做划分。理解成一个树形结构，叶子至多 $s$ 个，节点数也是 $O(s)$。因此总时间复杂度 $O(nms)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=401,S=61,V=2e4,Inf=0x3f3f3f3f,dx[]={-1,0,0,1},dy[]={0,-1,1,0};
int n,m,cnts,iso[N<<1][N<<1],isw[N<<1][N<<1],isx[N<<1][N<<1],vis[N<<1][N<<1],ans=Inf;
array<int,2>poss[S];
string mp[N];
int chksight(int msk,int x,int y){
    x+=N,y+=N;
    for(int i=-1;i<=1;i++)
        for(int j=-1;j<=1;j++){
            int tmp1=(iso[x+i][y+j]&msk),tmp2=(isw[x+i][y+j]&msk);
            if(tmp1&&tmp1!=msk)
                return tmp1;
            if(tmp2&&tmp2!=msk)
                return tmp2;
        }
    return 0;
}
void bfs(int msk){
    vector<array<int,2> >vec;
    queue<array<int,2> >q;
    int ret=0;
    q.push({0,0}),vec.push_back({0,0});
    vis[N][N]=1;
    while(!q.empty()){
        auto[x,y]=q.front();
        q.pop();
        int tmp=chksight(msk,x,y);
        if(tmp){
            for(auto[x,y]:vec)
                vis[N+x][N+y]=0;
            vector<array<int,2> >().swap(vec);
            queue<array<int,2> >().swap(q);
            return bfs(tmp),bfs(msk-tmp);
        }
        if(iso[N+x][N+y]&msk)
            ret++;
        for(int i=0,nx,ny;i<4;i++){
            nx=x+dx[i],ny=y+dy[i];
            if((isx[N+nx][N+ny]&msk)||vis[N+nx][N+ny])
                continue;
            q.push({nx,ny}),vec.push_back({nx,ny});
            vis[N+nx][N+ny]=1;
        }
    }
    for(auto[x,y]:vec)
        vis[N+x][N+y]=0;
    ans=min(ans,ret);
    return;
}
string program(){
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>mp[i];
        mp[i]=' '+mp[i];
    }
    for(int i=2;i<n;i++)
        for(int j=2;j<m;j++)
            if(mp[i][j]=='S')
                poss[cnts++]={i,j};
    for(int id=0;id<cnts;id++){
        auto[x,y]=poss[id];
        for(int i=1;i<=n;i++)
            for(int j=1;j<=m;j++){
                if(mp[i][j]=='o')
                    iso[N+i-x][N+j-y]|=(1ll<<id);
                if(mp[i][j]=='#')
                    isw[N+i-x][N+j-y]|=(1ll<<id);
                if(mp[i][j]=='#'||mp[i][j]=='X')
                    isx[N+i-x][N+j-y]|=(1ll<<id);
            }
    }
    bfs((1ll<<cnts)-1);
    print("{}",ans);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
