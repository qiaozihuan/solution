基环树上 DP。

1. 设 $down_u$ 表示 $u$ 只向下走的期望长度。
2. 设 $up_u$ 表示 $u$ 向上走到父亲的期望长度。
3. 设 $deg_u$ 表示 $u$ 的度数。
4. 设 $f_u$ 表示 $u$ 的父亲数（环上为 $2$，否则为 $1$）。
5. 设 $v\in son_u$。
6. 设环上有 $c$ 个节点。

先转移 $down$：

$$down_u=\dfrac{\sum w(u,v)+down_v}{deg_u-f_u}$$

然后转移 $up$：

对于子树内：

$$up_v=w(u,v)+\dfrac{up_uf_u+down_u(deg_u-f_u)-(w(u,v)+down_v)}{deg_u-1}$$

注意当没有环时，根节点的 $deg$ 可能为 $1$，需要特判为 $w(u,v)$。

对于环上：

$$up_{u}=\sum_{v\in \text{cycle}} P(u,v)(dis(u,v)+down_v)$$

分讨环两侧走的情况。特判走完环后不能回到原点，为 $P(u,v)\left(dis(u,v)+down_v\times\dfrac{deg_v-2}{deg_v-1}\right)$。

时间复杂度：$O(n+c^2)$。

空间复杂度：$O(n+c)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 100005
int n,m;
vector<pair<int,int>> e[MAXN];
bool vis[MAXN];
int deg[MAXN],f[MAXN];
double down[MAXN],up[MAXN];
double ans;
void get1(int u,int fa){
    for(auto [v,w]:e[u]){
        if(v==fa||vis[v]) continue ;
        if(!f[v]) f[v]=1;
        get1(v,u);
        down[u]+=down[v]+w;
    }
    if(deg[u]-f[u]>0){
        down[u]/=(deg[u]-f[u]);
    }
}
void get2(int u,int fa){
    for(auto [v,w]:e[u]){
        if(v==fa||vis[v]) continue ;
        if(deg[u]==1){
            up[v]=w;
        }else{
            up[v]=w+(up[u]*f[u]+down[u]*(deg[u]-f[u])-(w+down[v]))/(deg[u]-1);
        }
        get2(v,u);
    }
    ans+=(up[u]*f[u]+down[u]*(deg[u]-f[u]))/deg[u];
}
int d[MAXN];
vector<int> p;
int cnt=0;
int dis[MAXN][2];
inline int nxt(int x){
    return (x+1)%cnt;
}
inline int pre(int x){
    return (x+cnt-1)%cnt;
}
void init(){
    static queue<int> q;
    For(u,1,n){
        d[u]=deg[u];
        if(d[u]==1){
            q.push(u);
        }
    }
    while(!q.empty()){
        int u=q.front();
        q.pop();
        for(auto [v,w]:e[u]){
            if(d[v]==0) continue ;
            d[u]--;d[v]--;
            if(d[v]==1){
                q.push(v);
            }
        }
    }
    int s=-1;
    For(u,1,n){
        if(d[u]==2){
            s=u;
            break ;
        }
    }
    int u=s,fa=0;
    do{
        p.push_back(u);
        vis[u]=1;
        f[u]=2;
        for(auto [v,w]:e[u]){
            if(d[v]!=2||v==fa) continue ;
            fa=u;
            u=v;
            break ;
        }
    }while(u!=s);
    cnt=p.size();
    For(i,0,cnt-1){
        int u=p[i],v=p[nxt(i)];
        for(auto [to,w]:e[u]){
            if(to==v){
                dis[nxt(i)][0]=w;
                dis[i][1]=w;
                break ;
            }
        }
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout<<fixed<<setprecision(6);
    cin>>n>>m;
    For(i,1,m){
        int u,v,w;
        cin>>u>>v>>w;
        e[u].push_back({v,w});
        e[v].push_back({u,w});
        deg[u]++;deg[v]++;
    }
    if(m==n-1){
        get1(1,0);
        get2(1,0);
        cout<<ans/n<<endl;
        return 0;
    }
    init();
    For(i,0,cnt-1){
        get1(p[i],0);
    }
    For(i,0,cnt-1){
        int u=p[i];
        double P=0.5;
        for(int j=nxt(i);j!=i;j=nxt(j)){
            int v=p[j];
            if(nxt(j)==i){
                up[u]+=P*(dis[j][0]+down[v]);
            }else{
                up[u]+=P*(dis[j][0]+down[v]*(deg[v]-2)/(deg[v]-1));
            }
            P/=(deg[v]-1);
        }
        P=0.5;
        for(int j=pre(i);j!=i;j=pre(j)){
            int v=p[j];
            if(pre(j)==i){
                up[u]+=P*(dis[j][1]+down[v]);
            }else{
                up[u]+=P*(dis[j][1]+down[v]*(deg[v]-2)/(deg[v]-1));
            }
            P/=(deg[v]-1);
        }
    }
    For(i,0,cnt-1){
        get2(p[i],0);
    }
    cout<<ans/n<<endl;
    return 0;
}
```

:::
