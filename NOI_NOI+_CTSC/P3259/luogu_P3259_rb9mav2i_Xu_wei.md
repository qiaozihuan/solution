首先要计算红灯灯长 $a$，绿灯灯长 $b$ 的红绿灯的平均等待时间。  
当等红灯时，我们要等的时间在区间 $[0,a]$ 里随机取值，则等红灯平均等待时间是 $\frac{a}{2}$。  
到达一个红绿灯路口时有 $\frac{a}{a+b}$ 概率是红灯  $\frac{b}{a+b}$ 的概率是绿灯，绿灯等待的贡献是 $0$，红灯等待的贡献是 $\frac{a}{2}$，所以最终等待时间期望是 $\frac{a^2}{2\times(a+b)}$。  
如果 $k,limit$ 无限大，这道题就变为一道最短路板子，所以我们考虑分离这两个约束。  
注意到：  
- $limit$ 指的是车最多能走多长时间，可以看作车的油箱，是不能叠加的（比如不能连续经过多个加油站后剩余能走的时间 $>limit$）。
- 与上面类似，一个加油站最多只能加到 $limit$，不能累加。
- 不管在加油站加多少油，反正加一次耗费的时间都是 $cost$。

贪心的想，如果进入加油站并且要加油，就一定要加到最满。  
考虑车的行驶路线大致如下：  
起点，一段路，加油站，一段路，加油站，一段路，加油站，终点。  
这里的加油站可以作为一个起点，好处是到花费时间小于等于 $limit$ 的地方一定可以到。（其他点不能保证油是满的）  
可以考虑对加油站进行跑最短路，这样我们就可以去掉了 $limit$ 的约束。  
同时我们用 $dis_{i,j,k}$ 表示在第 $i$ 个加油站开始，到达第 $j$ 个节点经过 $k$ 个红绿灯的最短时间。  
接下来就是从起点出发，到达一些加油站后到达终点，可以用加油站这几个点见建一个新图。  
这里我们不知道加油站是否要停留来加油，但可以假设停留必定加油，假设有三个点 $u_1,u_2,u_3$，最短路径是 $u_1,u_2,u_3$，其中 $u_2$ 不加油，所以在第一阶段中 $u_1$ 到 $u_3$ 的路径耗时小于等于 $limit$，所以在第二阶段的建边中有从 $u_1$ 到 $u_3$ 的边，所以假设停留必定加油是可以的。  
::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
struct RP{
    int id;
    double t;
    bool f,g;
}a[10005];
struct wasd{
    int v;
    double w;
    friend bool operator<(wasd x,wasd y){
        return x.w>y.w;
    }
};
struct P{
    int id,f;
    double w;
    friend bool operator<(P x,P y){
        return x.w>y.w;
    }
};
struct Q{
    int id,c;
    double t;
    friend bool operator<(Q x,Q y){
        return x.t>y.t;
    }
};
int n,m,k,L,C,S,T;
double dis[55][10005][15],dp[55][15],sum=1e18;
bool vis[10005][15];
unordered_map<string,int>um;
vector<int>v;
vector<wasd>t[10005];
priority_queue<P>q;
void dijkstra(int s,int id){
    for(int i=1;i<=n;++i)for(int j=0;j<=k;++j)dis[id][i][j]=1000000000,vis[i][j]=0;
    dis[id][s][0]=0;
    q.push({s,0,0});
    while(!q.empty()){
        auto x=q.top();
        q.pop();
        if(vis[x.id][x.f])continue;
        vis[x.id][x.f]=1;
        for(auto i:t[x.id]){
            if(!a[i.v].f){
                if(dis[id][i.v][x.f]>i.w+dis[id][x.id][x.f]){
                    dis[id][i.v][x.f]=i.w+dis[id][x.id][x.f];
                    q.push({i.v,x.f,dis[id][i.v][x.f]});
                }
            }else if(x.f<k){
                if(dis[id][i.v][x.f+1]>i.w+dis[id][x.id][x.f]+a[i.v].t){
                    dis[id][i.v][x.f+1]=i.w+dis[id][x.id][x.f]+a[i.v].t;
                    q.push({i.v,x.f+1,dis[id][i.v][x.f+1]});
                }
            }
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>k>>L>>C;
    for(int i=1;i<=n;++i){
        double x,y;
        string z;
        cin>>z>>x>>y;
        a[i].id=um[z]=i;
        if(x==0)a[i].f=a[i].t=0;
        else a[i].f=1,a[i].t=1.0*x*x/(2*x+2*y);
        if(z=="end")T=i;
        if(z.find("gas")!=-1)a[i].g=1,v.push_back(i);
        else a[i].g=0;
        if(z=="start")S=i,a[i].g=1,v.push_back(i);
    }
    for(int i=1;i<=m;++i){
        string x,y,z;
        double w;
        cin>>x>>y>>z>>w;
        t[um[x]].push_back({um[y],w});
        t[um[y]].push_back({um[x],w});
    }
    for(int i=0;i<v.size();++i)dijkstra(v[i],i+1);
    int s=v.size(),si=-1;
    for(int i=0;i<s;++i)if(v[i]==S){
        si=i;
        break;
    }
    for(int i=0;i<=s;++i)for(int j=0;j<=k;++j)dp[i][j]=1e18;
    dp[si][0]=0;
    priority_queue<Q>q;
    q.push({si,0,0});
    while(!q.empty()){
        Q x=q.top();
        q.pop();
        if(x.t>dp[x.id][x.c]+1e-9)continue;
        if(x.id==s)continue;
        int u=v[x.id],id=x.id+1;
        for(int i=0;i<=s;++i){
            if(i==x.id)continue;
            int z=(i==s?T:v[i]);
            for(int j=0;j<=k-x.c;++j){
                double w=dis[id][z][j];
                if(w>L+1e-9)continue;
                double p=x.t+w+(i==s?0:C);
                if(p<dp[i][x.c+j]-1e-9){
                    dp[i][x.c+j]=p;
                    q.push({i,x.c+j,p});
                }
            }
        }
    }
    for(int i=0;i<=k;++i)sum=min(sum,dp[s][i]);
    cout<<fixed<<setprecision(3)<<sum;
    return 0;
}
```
::::
