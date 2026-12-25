## 题目描述：

给定一张网格，有 $p$ 个笼子，每个笼子对应一个动物，每个动物会有一个速度，并且会给出某个时间点时一只动物的位置，需要你求出每只动物属于哪只笼子。

## 思路：

首先由于一个动物只能匹配一个笼子，就可以联想到 **二分图最大匹配** 。

如果一只动物多次被观测到，那么明显可以只保留最先被观测的位置，因为后续所有被观测到的位置都可以由最先被观测到的位置转移过来。

将已知动物的位置求出来后，我们便可以跑一个 bfs 来求出该动物在限定时间内可以到达的位置，如果某个位置上有笼子，就将该动物与这个笼子连边。

**连边** 表示该动物可以被分配到这个笼子。

至于从未被观测到的动物，它可能从任意一个笼子跑出，便可以与所有笼子连边。

由于 $1 \leq n,p \leq 100 $ 所以 bfs 可以通过。

建完图之后，便是一个 **二分图最大匹配** 的模板，如果不会，建议移步[二分图最大匹配](https://www.luogu.com.cn/problem/P3386)。

连边时需要注意，原题中笼子和动物编号都为 $1 \sim p$，为了方便处理，可以将动物编号整体后移 $p$ 位。

## CODE:
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 3e2+5;

int n,p,r;
struct lzxy{
    int x,y;
}lzwz[N];//笼子坐标
vector<int> lz[N][N];//对于每一个位置所存在的笼子编号
vector<int> e[N];
char a[N][N];
bool cxg[N];//该动物是否出现过
int v[N];
struct dww{
    int x,y;
    int sj;
}dw[N];//动物的坐标 以及出现的时间

int dx[8]={0,0,-1,1};
int dy[8]={1,-1,0,0};
struct node{
    int x,y;
    int step;
};
queue<node> q;
int vis[N][N];
void bfs(int sx,int sy,int maxs,int id){
    q.push({sx,sy,0});
    while(!q.empty()){
        node f=q.front();
        q.pop();
        if(lz[f.x][f.y].size()){//如果该位置上有笼子
            for(int i=0;i<lz[f.x][f.y].size();i++){
                int v=lz[f.x][f.y][i];
                e[id].emplace_back(v);//连边 注意单向边
            }
        }
        if(f.step==maxs) continue;//步数已经达到上限
        for(int i=0;i<4;i++){
            int wx=f.x+dx[i];
            int wy=f.y+dy[i];
            if(wx<1||wx>n||wy<1||wy>n||a[wx][wy]=='*') continue;
            if(vis[wx][wy]==id) continue;
            vis[wx][wy]=id;
            q.push({wx,wy,f.step+1});
        }
    }
}

int match[N],vis_ef[N];
bool dfs(int u){
    for(int i=0;i<e[u].size();i++){
        int v=e[u][i];
        if(!vis_ef[v]){
            vis_ef[v]=1;    
            if(!match[v]||dfs(match[v]))
                return match[v]=u,1;
        }
    }
    return false;
}//二分图最大匹配模板

struct ansns{
    int id;
    int x,y;
} ans[N];
void solve(){
    cin>>n;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
            cin>>a[i][j];
    cin>>p;
    for(int i=1,lx,ly;i<=p;i++){
        cin>>lx>>ly;
        lzwz[i].x=lx;
        lzwz[i].y=ly;
        lz[lx][ly].emplace_back(i);//存该位置上笼子编号
        dw[i+p].sj=1e9;//初始化动物时间
    }
    for(int i=p+1;i<=2*p;i++) cin>>v[i];//后移 p 位便于处理
    cin>>r;
    for(int i=1,lt,lx,ly,id;i<=r;i++){
        cin>>lt>>lx>>ly>>id;
        id+=p;//后移
        cxg[id]=1;
        if(dw[id].sj<=lt) continue;//只取最先被观测到的
        dw[id]={lx,ly,lt};
    }
    for(int i=p+1;i<=2*p;i++){
        if(cxg[i])
            bfs(dw[i].x,dw[i].y,1ll*dw[i].sj*v[i],i);
        else
            for(int j=1;j<=p;j++) e[i].emplace_back(j);//将动物与所有笼子连边
    }
    for(int i=p+1;i<=2*p;i++){
        for(int j=1;j<=p;j++) vis_ef[j]=0;
        if(!match[i]){
            dfs(i);
        }
    }//二分图最大匹配模板
    for(int i=1;i<=p;i++){
        ans[match[i]-p].id=match[i]-p;//因为后移 p 位，需要重新减去
        ans[match[i]-p].x=lzwz[i].x;
        ans[match[i]-p].y=lzwz[i].y;
    }//匈牙利算法求出的是每个笼子所对应的动物编号，需要重新记录答案
    for(int i=1;i<=p;i++) cout<<ans[i].id<<" "<<ans[i].x<<" "<<ans[i].y<<"\n";
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int T=1;
    while(T--) solve();
    return 0;
}
```
