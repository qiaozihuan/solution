## 题目大意

题意很清楚了，就不解释了。

## 分析

显然的，这种问题可以建模成一个图论问题，先建立一个虚根，向每种商品连边，边权为 $c_im_i$，然后对于每种优惠，从 $A$ 向 $B$ 连边，边权为 $Pm_B$，然后跑最小树形图就做完了。

当然这样是错的，比如说如果选了 $A$ 可以优惠 $B$，选了 $B$ 可以优惠 $A$，像刚才那样做只能享受到其中一种优惠，但是我们完全可以先买一件 $A$，再买 $B$，然后再买剩下的 $A$，所以我们可以把一个节点拆成两部分，表示买 $1$ 件和买 $m_i-1$ 件，第一个节点代表首次购买该商品（享受原价或优惠价，用来优惠其他商品），第二个节点代表后续购买该商品的剩余数量（享受已获得的优惠价），连边方式同上，再跑最小树形图就完事了。

## 代码实现

```cpp
#include<bits/stdc++.h>
#define INF 1000000.5
#define pii pair<double,int>
using namespace std;
const int N=105,M=1e4+5;
int n,p,m,u,v,num[N],root,id[N],vis[N];
double c;
pii in[N];
struct stu{
    int u,v;
    double w;
}E[M];
double solve(){
    double ans=0;
    while(1){
        for(int i=1;i<=n;i++)
            in[i]={INF,-1},id[i]=vis[i]=-1;
        for(int i=1;i<=m;i++)
        {
            if(E[i].u==E[i].v||E[i].v==root)continue;
            in[E[i].v]=min(in[E[i].v],pii{E[i].w,E[i].u});
        }
        for(int i=1;i<=n;i++){
            if(i!=root&&in[i].second==-1)return -1;
        }
        int cnt=0;
        in[root].first=0;
        for(int i=1;i<=n;i++)
        {
            ans+=in[i].first;
            int v=i;
            while(v!=root&&id[v]==-1&&vis[v]!=i){
                vis[v]=i;
                v=in[v].second;
            }
            if(v!=root&&id[v]==-1){
                cnt++;
                for(int u=in[v].second;u!=v;u=in[u].second)
                    id[u]=cnt;
                id[v]=cnt;
            }
        }
        if(!cnt)return ans;
        for(int i=1;i<=n;i++)
            if(id[i]==-1)id[i]=++cnt;
        root=id[root];
        n=cnt;
        cnt=0;
        for(int i=1;i<=m;i++)
        {
            if(id[E[i].u]==id[E[i].v])continue;
            E[i].w-=in[E[i].v].first;
            E[i].u=id[E[i].u];
            E[i].v=id[E[i].v];
            E[++cnt]=E[i];
        }
        m=cnt;
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    root=2*n+1;
    for(int i=1;i<=n;i++)
    {
        cin>>c>>num[i];
        //2*i-1表示买1件i商品，2*i表示买num_i-1件i商品 
        if(num[i]==0){
            E[++m]=(stu){root,2*i-1,0};
            E[++m]=(stu){root,2*i,0};//这种情况不用管，但还是要连边，不然找不到入边会判无解 
        }else{
            E[++m]=(stu){root,2*i-1,c};//拆点 
            E[++m]=(stu){root,2*i,c*(num[i]-1)};
        }
    }
    cin>>p;
    for(int i=1;i<=p;i++)
    {
        cin>>u>>v>>c;
        if(!num[u])continue;
        E[++m]=(stu){2*u-1,2*v-1,c};//优惠方案 
        E[++m]=(stu){2*u-1,2*v,c*(num[v]-1)};
    }
    n=root;
    printf("%.2lf",solve());
    return 0;
}
```
