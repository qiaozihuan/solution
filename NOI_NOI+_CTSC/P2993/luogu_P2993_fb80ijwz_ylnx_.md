### 前置知识

最短路树，点分治。建议学一下这两个知识再来看这题。

### 思路

先建出一棵字典序最小的最短路树，然后点分治。

先说建树，因为是要序列字典序最小，所以用字符串存一下最短路经过了哪些点，注意到一个问题，这个序列字典序比的是点编号大小，不是单纯字典序，所以要加一下前导零，使所有的数转成字符串后都是等长的才能正确处理，剩余部分就是正常跑最短路然后记前驱，建出最短路树。

然后是点分治部分。对于一棵以 $u$ 为根的子树，记 $med_{i}$ 为深度为 $i$ 的点中距离最远的距离长度，记 $cnt_{i}$ 为深度为 $i$ 的点中的最长距离的数量，然后去暴力合并就行了。

代码如下：

```c++
#include<bits/stdc++.h>
#define int long long
#define rep(i,l,r) for(int i=l;i<=r;i++)
#define per(i,l,r) for(int i=l;i>=r;i--)
#define pb push_back
#define ull unsigned long long
#define map unordered_map
#define il inline
using namespace std;
const int N=3e4+5;
il int rd(){
    int res=0;
    int f=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')f=-f;
        ch=getchar();
    }
    while(isdigit(ch)){
        res=(res<<3)+(res<<1)+(ch^48);
        ch=getchar();
    }
    return res*f;
}
il void wt(int x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)wt(x/10);
    putchar(x%10+'0');
    return ;
}
struct node{
    int v,w;
};
struct edge{
    int u,dis;
    il bool operator<(const edge&o)const{
        return dis>o.dis;
    }
};
int n,m,k;
int rt;
int MX;
int sum;
int Ans;
int Cnt;
int MAX;
int d[N];
int mx[N];
int Mx[N];
int Ct[N];
int sz[N];
int dis[N];
int vis[N];
int cnt[N];
int med[N];
int dep[N];
node pre[N];
string path[N];
vector<node>c[N];
vector<node>g[N];
il void dijkstra(){
    priority_queue<edge>pq;
    rep(i,2,n)dis[i]=1e18;
    pq.push({1,0});
    path[1]="";
    while(pq.size()){
        int u=pq.top().u;
        int d=pq.top().dis;
        pq.pop();
        if(d!=dis[u])continue;
        for(auto &[v,w]:g[u]){
            string t=to_string(v);
            while(t.size()<5)t="0"+t;
            if(dis[v]>dis[u]+w){
                dis[v]=dis[u]+w;
                pre[v]={u,w};
                path[v]=path[u]+'/'+t;
                pq.push({v,dis[v]});
            }else if(dis[v]==dis[u]+w){
                string nw=path[u]+'/'+t;
                if(path[v]>nw){
                    path[v]=nw;
                    pre[v]={u,w};
                }
            }
        }
    }
    return ;
}
il void build(){
    rep(u,2,n){
        auto &[v,w]=pre[u];
        c[u].pb({v,w});
        c[v].pb({u,w});
    }
    return ;
}
il void get_rt(int u,int fa){
    sz[u]=1;
    mx[u]=0;
    for(auto &[v,w]:c[u]){
        if(v==fa||vis[v])continue;
        get_rt(v,u);
        sz[u]+=sz[v];
        mx[u]=max(mx[u],sz[v]);
    }
    mx[u]=max(mx[u],sum-sz[u]);
    if(mx[u]<mx[rt])rt=u;
    return ;
}
il void get_dis(int u,int fa){
    dep[u]=dep[fa]+1;
    MX=max(MX,dep[u]);
    if(dis[u]>med[dep[u]]){
        med[dep[u]]=dis[u];
        cnt[dep[u]]=1;
    }else if(dis[u]==med[dep[u]])cnt[dep[u]]++;
    for(auto &[v,w]:c[u]){
        if(v==fa||vis[v])continue;
        dis[v]=dis[u]+w;
        get_dis(v,u);
    }
    return ;
}
il void cal(int u){
    Mx[0]=0;
    Ct[0]=1;
    MAX=0;
    for(auto &[v,w]:c[u]){
        if(vis[v])continue;
        dis[v]=w;
        MX=0;
        get_dis(v,0);
        MAX=max(MAX,MX);
        rep(i,1,MX){
            if(k-1-i>=0){
                if(med[i]+Mx[k-1-i]>Ans){
                    Ans=med[i]+Mx[k-1-i];
                    Cnt=cnt[i]*Ct[k-1-i];
                }else if(med[i]+Mx[k-1-i]==Ans)Cnt+=cnt[i]*Ct[k-1-i];
            }
        }
        rep(i,1,MX){
            if(med[i]>Mx[i]){
                Mx[i]=med[i];
                Ct[i]=cnt[i];
            }else if(med[i]==Mx[i])Ct[i]+=cnt[i];
            med[i]=0;
            cnt[i]=0;
        }
    }
    rep(i,1,MAX){
        Mx[i]=0;
        Ct[i]=0;
    }
    return ;
}
il void solve(int u){
    vis[u]=1;
    cal(u);
    for(auto &[v,w]:c[u]){
        if(vis[v])continue;
        rt=0;
        sum=sz[v];
        get_rt(v,u);
        solve(rt);
    }
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    n=rd();
    m=rd();
    k=rd();
    rep(i,1,m){
        int u,v,w;
        u=rd();
        v=rd();
        w=rd();
        g[u].pb({v,w});
        g[v].pb({u,w});
    }
    dijkstra();
    build();
    rt=0;
    mx[0]=1e18;
    sum=n;
    get_rt(1,0);
    solve(rt);
    wt(Ans);
    putchar(' ');
    wt(Cnt);
    return 0;
}
```
