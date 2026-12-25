# $\tt Solution$

对于每一个节点 $u$，流入 $u$ 的电流等于流出 $u$ 的电流（基尔霍夫电流定律）。设能通过恰好一个电阻到达 $u$ 的节点所组成集合为 $S_I$，能从 $u$ 通过恰好一个电阻到达的节点所组成的集合为 $S_O$。

由**基尔霍夫电流定律**得

$$
\sum_{x\in S_I}I_{x\to u}=\sum_{y\in S_O}I_{u\to y}
$$

由**欧姆定律**得

$$
\sum_{x\in S_I}\dfrac{U_{x\to u}}{R_{x\to u}}=\sum_{y\in S_O}\dfrac{U_{u\to y}}{R_{u\to y}}
$$

一个导体两端的电压显然可以用电势差来形容，即 $U_{A\to B}=\varphi_A-\varphi_B$。所以

$$
\sum_{x\in S_I}\dfrac{\varphi_x-\varphi_u}{R_{x\to u}}=\sum_{y\in S_O}\dfrac{\varphi_u-\varphi_y}{R_{u\to y}}
$$

因为 $S_I\cap S_O=\varnothing$，所以式子可以移项为

$$
\sum_{x\in S_I\cup S_O}\dfrac{1}{R_{x\to u}}\varphi_x-\sum_{x\in S_I\cup S_O}\dfrac{1}{R_{x\to u}}\varphi_u=0
$$

那么可以将每一个 $\varphi_i$ 看作未知数，高斯消元解出 $\varphi_i$。

对于每次询问 $a_i,b_i$ 之间的电压，也就是求两点间的电势差，所以答案为 $\varphi_{a_i}-\varphi_{b_i}$。

# $\tt Code$

```cpp
#include<bits/stdc++.h>
using namespace std;
const double eps=1e-12;
int n,m,K,q;
double V[205],a[205][205],phi[205];
struct edge{
    int v;
    double w;
};
vector<edge>G[206];
void gauss(){
    for(int i=1;i<=n;i++){
        int id=0;
        for(int j=i;j<=n;j++){
            if(abs(a[j][i])>abs(a[id][i])){
                id=j;
            }
        } 
        for(int j=1;j<=n+1;j++){
            swap(a[i][j],a[id][j]);
        }
        for(int j=n+1;j>=i;j--){
            a[i][j]/=a[i][i];
        }
        for(int j=i+1;j<=n;j++){
            double t=a[j][i];
            for(int k=i;k<=n+1;k++){
                a[j][k]-=t*a[i][k];
            }
        }
    }
    for(int i=n;i>=1;i--){
        for(int j=i+1;j<=n;j++){
            a[i][n+1]-=a[i][j]*phi[j];
        }
        phi[i]=a[i][n+1];
    }
    return;
}
int main(){
    cin>>n>>m>>K>>q;
    for(int i=1,u;i<=K;i++){
        cin>>u;
        cin>>V[u];
    }
    for(int i=1,u,v;i<=m;i++){
        double w;
        cin>>u>>v>>w;
        G[u].push_back({v,w}),G[v].push_back({u,w});
    }
    for(int u=1;u<=n;u++){
        if(abs(V[u])>eps){
            a[u][u]=1,a[u][n+1]=V[u];
        }else{
            for(auto i:G[u]){
                int v=i.v;
                double w=i.w;
                a[u][v]+=1.0/w,a[u][u]-=1.0/w;//可能两点之间有多个电阻并联 所以要用 +=
            }
        }
    }
    gauss();
    while(q--){
        int x,y;
        cin>>x>>y;
        cout<<fixed<<setprecision(2)<<phi[x]-phi[y]<<"\n";
    }
    return 0;
} 
```
