来一个 $\mathcal O(n^3)$ 的题解，做这道题的人好少啊，其实根本没有黑。

---

简要题意。一个三角形能被涂色当且仅当满足下列条件中的任意一个：

+ 它**斜边**相邻的那**一个**三角形被涂色；
+ 它**直角边**相邻的**两个**三角形被涂色。

$\forall (x,y)$，你需要求出给该格子上两个三角形涂色时，盘面上最少有多少个涂色的三角形。

---

首先考虑一个比较暴力的 $\mathcal O(n^4)$。

枚举当前求解的格子 $(x,y)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/wpwfv62x.png)

这样的蓝色格子。你考虑我们涂色的顺序一定是“...-橙-黄”或“...-黄-橙”。所以我们可以枚举**先涂色哪个三角形**。这里用 $L(x,y)$ 表示直角边占据正方形左边的那个三角形，$R(x,y)$ 表示另一个。图中橙色、紫色均为 $L(\cdots,\cdots)$。

以“...-橙-黄”为例。那么你发现，在橙色涂色的时候，黄色一定未涂色。那么橙色能涂色依赖于两个绿色。而两个绿色显然不可能是因为“直角边相邻两个三角形涂色”而可以涂色的（因为橙色是在它们之后涂色的），所以绿色还要依赖“斜边相邻”的紫色。

把依赖关系表述为一个有向图。如果有环就完了，否则是一个 DAG，查询 DAG 上可到达多少个点，dfs 即可。单次 dfs 是 $\mathcal O(n^2)$ 的。

---

考虑更智慧的做法。

上述做法的瓶颈在于，对于每个 $(x,y)$ 都要重新建图，重新跑一遍。

一个重要观察是：

> 在处理 $L(x,y)$ 的答案时，我们一定有 $L(x,y-1) \subset L(x,y)$。

**证.** 对于上述图片，我们有橙色三角形依赖于左侧紫色三角形，证毕。

所以我们其实可以对于同一行（$x$ 相同的格子）不用重新建图，即可 dfs 处理答案。这样的话每一行均摊 $\mathcal O(n^2)$，总时间复杂度 $\mathcal O(n^3)$。

:::success[示范代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=405,inf=1e8;
int n,m,cur,L[N][N],R[N][N];
int vis[N][N];
char s[N][N];

int dfs(int x,int y,int typ){
    if(vis[x][y]==-1){return inf;}
    if(vis[x][y]||!x||!y||x>n||y>m)return 0;
    vis[x][y]=-1;
    int ret=2;
    if(typ==0){
        if(s[x][y]=='N'){
            ret+=dfs(x,y-1,0);
            ret+=dfs(x+1,y,s[x+1][y]=='N'?0:1);
        }else{
            ret+=dfs(x,y-1,0);
            ret+=dfs(x-1,y,s[x-1][y]=='N'?1:0);
        }
    }else{
        if(s[x][y]=='N'){
            ret+=dfs(x,y+1,1);
            ret+=dfs(x-1,y,s[x-1][y]=='N'?1:0);
        }else{
            ret+=dfs(x,y+1,1);
            ret+=dfs(x+1,y,s[x+1][y]=='N'?0:1);
        }
    }
    if(ret<inf)vis[x][y]=1;
    else ret=inf;
    return ret;
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>(s[i]+1);
    for(int i=1;i<=n;i++){
        memset(vis,0,sizeof vis);
        // 1. 处理 L(i,*)
        cur=0;
        for(int j=1;j<=m;j++){
            L[i][j]=L[i][j-1]+dfs(i,j,0);
            if(L[i][j]>inf)L[i][j]=inf;
        }
        memset(vis,0,sizeof vis);
        // 2. 处理 R(i,*)
        cur=0;
        for(int j=m;j;j--){
            R[i][j]=R[i][j+1]+dfs(i,j,1);
            if(R[i][j]>inf)R[i][j]=inf;
        }
        for(int j=1;j<=m;j++){
            int ans=min(L[i][j],R[i][j]);
            if(ans<inf)cout<<ans<<' ';
            else cout<<"-1 ";
        }
        cout<<'\n';
    }
}
```
:::
