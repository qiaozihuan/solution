### 题面
>辗转经由他人唇齿
>
>多少日夜听闻你的故事
>
>难道这情之一字
>
>竟连抛生死亦不可探知

给一棵带边权的树，求每次询问求 $l$ 到 $r$ 路径上最长不降子序列长度。

### 思路
~~关于我刷题看到这么有诗意的一道（省略形容词）题，就不再赘述。~~

思路挺简单的，回顾一下我们正常求 $[l,r]$ 的二维动态规划，其实是枚举每个数，枚举放在那个数后面。但这题边权出奇的小，我们可以直接记录一段路径最大最小值。

于是简单的倍增加 dp。

记录 $f_{i,j,k,p}$ 为从 $i$ 出发的到第 $2^j$ 个祖先的路径上最小值为 $k$，最大值为 $p$ 的最长的值，$fa_{i,j}$ 是 $i$ 开始第 $2^j$ 个祖先。

转移就出来了：

- $f_{i,j,k,p}=\sum_{l=\min(k,p)}^{\max(k,p)}\max(f_{i,j,k,p},f_{i,j-1,k,l}+f_{fa_{i,j-1},j-1,l,p})$

对于查询操作，可以将其分为 $l$ 到 $\operatorname{LCA}(l,r)$ 和 $\operatorname{LCA}(l,r)$ 到 $r$，分别求一下再合并就行了。

### 代码
```cpp
#include<bits/stdc++.h>
#define int long long 
#define Maxn 300000 
#define Macn 300000 
using namespace std;
int fa[Maxn][30],dep[Maxn];
struct DP {
    int leaf[6][6];
} f[Maxn][30];
struct Road{int to,val;};
vector<Road> q[Maxn];
void prepare(int x,int F) {
    dep[x]=dep[F]+1;
    fa[x][0]=F;
    for(int i=1;i<=25;i++) {
        fa[x][i]=fa[fa[x][i-1]][i-1];
        if(!fa[x][i])break;
        for(int j=1;j<6;j++)
            for(int k=1;k<6;k++)
                for(int p=min(j,k);p<=max(j,k);p++)
                    f[x][i].leaf[j][k]=max(f[x][i].leaf[j][k],f[x][i-1].leaf[j][p]+f[fa[x][i-1]][i-1].leaf[p][k]);
    }
    for(Road u:q[x]) {
        if(u.to == F)continue;
        for(int i=1;i<6;i++)
            for(int j=1;j<6;j++)
                if(min(i,j)<=u.val&&u.val<=max(i,j))
                    f[u.to][0].leaf[i][j]=1;
        prepare(u.to,x);
    }
}
int res[Maxn][2][2],tot[2],flag;
void solve(int u,int v) {
    tot[0]=tot[1]=0,flag=1;
    if(dep[u] > dep[v])
        flag=0,swap(u,v);
    for(int i=25;i>=0;i--) {
        if(dep[fa[v][i]] >= dep[u]) {
            res[++tot[flag]][flag][0]=v;
            res[tot[flag]][flag][1]=i;
            v=fa[v][i];
        }
    }
    for(int i=25;i>=0;i--) {
        if(fa[u][i] != fa[v][i]) {
            res[++tot[flag^1]][flag^1][0]=u;
            res[tot[flag^1]][flag^1][1]=i;
            res[++tot[flag]][flag][0]=v;
            res[tot[flag]][flag][1]=i;
            u=fa[u][i],v=fa[v][i];
        }
    }
    if(u == v)return ;
    res[++tot[flag^1]][flag^1][0]=u;
    res[tot[flag^1]][flag^1][1]=0;
    res[++tot[flag]][flag][0]=v;
    res[tot[flag]][flag][1]=0;
}
int solve_last() {
    DP resx[2][30];
    for(int i=1;i<6;i++)
        for(int j=1;j<6;j++)
            for(int l=0;l<25;l++)
                resx[0][l].leaf[i][j]=resx[1][l].leaf[i][j]=0;
    for(int _=0;_<2;_++)
        for(int i=1;i<=tot[_];i++)
            for(int j=1;j<6;j++)
                for(int k=1;k<6;k++)
                    for(int p=min(j,k);p<=max(j,k);p++)
                        resx[_][i].leaf[j][k]=max(resx[_][i].leaf[j][k],resx[_][i-1].leaf[j][p]+f[res[i][_][0]][res[i][_][1]].leaf[p][k]);
    int maxn = 0;
    for(int i=1;i<6;i++) {
        for(int j=i;j<6;j++) {
            int ans=0;
            for(int k=i;k<=j;k++)
                ans=max(ans,resx[0][tot[0]].leaf[i][k]+resx[1][tot[1]].leaf[j][k]);
            maxn=max(maxn,ans);
        }
    }
    return maxn;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int n,m;
    cin>>n;
    for(int i=1;i<n;i++) {
        int u,v,w;
        cin>>u>>v>>w;
        q[u].push_back({v,w});
        q[v].push_back({u,w});
    } prepare(1,0);
    cin>>m;
    while(m--) {
        int u,v;
        cin>>u>>v;
        solve(u,v);
        cout<<solve_last()<<"\n";
    }
    return 0;
}
```
