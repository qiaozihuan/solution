将网格视为有源汇图，跑一遍网络流，可以通过 Small 数据集。瓶颈在于点数过多。

可以转化为找到一条割线使得其所割边的容量之和最小。

视网格左右两侧均为建筑，则割线必定是“建筑 $\rightarrow$ 水流 $\rightarrow$ 建筑 $\rightarrow\cdots\rightarrow$ 建筑”的形式。

容易计算相邻建筑间所能通过的最大流量。

以建筑为点，以流量为权连边，分别以左右两侧为起点和终点跑一边 dijkstra。无需堆劣化。

时间复杂度 $\mathcal{O}(n^2)$，空间复杂度 $\mathcal{O}(n^2)$。

:::success[[GCJ 2014 #2] Don't Break The Nile - P13258.cpp]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int maxn=1005;
int w,h,b,px[maxn],py[maxn],qx[maxn],qy[maxn];
int dis[maxn],vis[maxn],cap[maxn][maxn];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    int t;cin>>t;
    for(int Case=1;Case<=t;Case++){
        cin>>w>>h>>b;
        for(int i=1;i<=b;i++) cin>>px[i]>>py[i]>>qx[i]>>qy[i];
        ++b,px[b]=qx[b]=-1,py[b]=0,qy[b]=h-1;
        ++b,px[b]=qx[b]=w,py[b]=0,qy[b]=h-1;
        dis[0]=1e9;
        for(int i=1;i<=b;i++){
            dis[i]=1e9;
            vis[i]=0;
            for(int j=1;j<=b;j++){
                cap[i][j]=max(0,max(max(px[i]-qx[j],px[j]-qx[i]),max(py[i]-qy[j],py[j]-qy[i]))-1);
            }
        }
        dis[b-1]=0;
        for(int cnt=1;cnt<=b;cnt++){
            int pos=0;
            for(int i=1;i<=b;i++){
                if(!vis[i] && dis[i]<dis[pos]) pos=i;
            }
            vis[pos]=1;
            for(int i=1;i<=b;i++){
                dis[i]=min(dis[i],dis[pos]+cap[pos][i]);
            }
        }
        cout<<"Case #"<<Case<<": "<<dis[b]<<"\n";
    }
    return 0;
}
```
:::

:::info[简单优化喜提洛谷当前最优解]
<https://www.luogu.com.cn/record/243445159>
:::
