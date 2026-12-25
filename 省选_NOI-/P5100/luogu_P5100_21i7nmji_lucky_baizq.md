A.[P5100 [JOI 2017 Final] 足球 / Soccer - 洛谷](https://www.luogu.com.cn/problem/P5100)

题意：多个人在二位平面上踢球，每次只能向平行于坐标轴的方向踢球代价 $A \times dis +B$ 或任意走并控球 $C\times dis$ 求 $1$ 号球员脚中的球传给 $n$ 号球员最小花费。

没用的性质：存在最优策略，使得球员只会从起点到终点的方向移动。

自己发现的一个复杂度劣的 dp 设 $dp_{i,j,0/1}$ 表示球在 $(i,j)$ 这个位置，是否有人控球的最小花费，转移讨论较多，复杂度 $O(n^3)$ 带 $4$ 倍常数。

考虑本质在干什么，无非是在控球还是向上/下/左/右传球之间来回切换，最小花费启发我们使用最短路建边的方式解决此问题。发现可以分层，设置 $3$ 层点，分别表示：

1. 有人控球
2. 左右方向传球
3. 上下方向传球

连边就是控球 $\to$ 传球连边权为 $B$ 的边，传球之间连边权为 $A$ 的边，控球之间连边权为 $C$ 的边，从传球变成控球，必须要有一个人来接应这个球。所以连边权为 $C×K$ 的边，$K$ 是离球落地这个点最近的球员的距离。

这个 $K$ 可以简单地通过多源 BFS 求出（做题时我糖了不会这个），代码是简单的。

Code：同是天涯沦落人， 相逢何必曾相识！

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define fi first
#define se second

const int N=1010,dx[5]={0,0,0,1,-1},dy[5]={0,1,-1,0,0};

int h,w,A,B,C,n;

int s[N*N*3],t[N*N*3],md[N*N*3],b[N*N*3],b1[N*N*3];

int dis[N*N*3];

int get(int s,int t){
    return s*(w+1)+t;
}

vector<pii> f[N*N*3];

void dij(int s){
    memset(dis,0x3f,sizeof dis);
    priority_queue<pii,vector<pii>,greater<pii> > q;q.push({0,s});
    dis[s]=0;
    while(q.size()){
        int u=q.top().se;q.pop();
//        cout<<u<<'\n';
        if(b1[u])continue;
        b1[u]=1;
        for(auto[v,w]:f[u]){
//            cout<<v<<" ";
            if(dis[v]>dis[u]+w&&!b1[v]){
                dis[v]=dis[u]+w;
                q.push({dis[v],v});
            }
        }
//        cout<<'\n';
    }
}

signed main(){
    cin>>h>>w;
    cin>>A>>B>>C;
    cin>>n;queue<int> q;
    memset(md,0x1f,sizeof md);
    for(int i=1;i<=n;i++){
        cin>>s[i]>>t[i];
        q.push(s[i]*(w+1)+t[i]);
        md[s[i]*(w+1)+t[i]]=0;
        b[get(s[i],t[i])]=1;
    }
    while(!q.empty()){
        int p=q.front();
        q.pop();
        int x=p/(w+1),y=p%(w+1);
        for(int i=1;i<=4;i++){
            int px=x+dx[i],py=y+dy[i];
            if(px<0||px>h||py<0||py>w)continue;
            if(!b[get(px,py)]){
                b[get(px,py)]=1;
                md[get(px,py)]=md[p]+1;
                q.push(get(px,py));
            }
        }
    }
    int cha=(w+1)*(h+1);
    for(int i=0;i<=(w+1)*h+w;i++){
        int px=i/(w+1),py=i%(w+1);
        if(px<0||px>h||py<0||py>w)continue;
        for(int j=1;j<=4;j++){
            int px1=px+dx[j],py1=py+dy[j];
            if(px1<0||px1>h||py1<0||py1>w)continue;
            f[i].push_back({get(px1,py1),C});
        }
        f[i].push_back({i+cha,B});
        f[i].push_back({i+cha+cha,B});    
    }
    for(int i=0;i<=(w+1)*h+w;i++){
        int px=i/(w+1),py=i%(w+1);
        if(px<0||px>h||py<0||py>w)continue;
        for(int j=1;j<=2;j++){
            int px1=px+dx[j],py1=py+dy[j];
            if(px1<0||px1>h||py1<0||py1>w)continue;
            f[i+cha].push_back({cha+get(px1,py1),A});
        }
        f[i+cha].push_back({i,C*md[i]});
    }
    for(int i=0;i<=(w+1)*h+w;i++){
        int px=i/(w+1),py=i%(w+1);
        if(px<0||px>h||py<0||py>w)continue;
        for(int j=3;j<=4;j++){
            int px1=px+dx[j],py1=py+dy[j];
            if(px1<0||px1>h||py1<0||py1>w)continue;
            f[i+cha+cha].push_back({cha+cha+get(px1,py1),A});
        }
        f[i+cha+cha].push_back({i,C*md[i]});
    }
    dij(get(s[1],t[1]));
    cout<<dis[get(s[n],t[n])];
    return 0;
}
```
