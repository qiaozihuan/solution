# [ICPC2021 Nanjing R] Paimon's Tree

## 题意

给定一棵 $n+1$ 个点的树，和一个长度为 $n$ 的序列 $a$，现在你需要任选一个点，从这个点开始扩大连通块（即每次选一个与连通块相连的点将它加入连通块），然后以扩大顺序给边赋权值，输出能得到的最大**直径**。

## 分析

容易想到动态规划。

直接想不太好像，我们换一种思路：

如果钦定一条路径 $(u,v)$ 作为直径，应该怎么动态规划？

发现一条路径就是一个区间，可以直接跑区间动态规划。

设 $f_{l,r,k}$ 表示现在区间 $[l,r]$ 被加入连通块，已经赋值了 $k$ 次时的答案。

转移时考虑第 $k+1$ 次是否在区间上，每次转移有两种选择：

1. 使区间左边或右边长度增加，可转移到 $f_{l-1,r,k+1},f_{l,r+1,k+1}$。

2. 将区间相连的冗余边赋值，可转移到 $f_{l,r,k+1}$。

因为冗余数量有限，所以 $k$ 有上界 $sum$，发现得知 $l,r$ 后可以直接求出来，如下图：

![](https://cdn.jsdelivr.net/gh/sunzz3183/szzphoto@img/img/202402052017085.png)

既可以总数减去区间两端点多出的部分，也可以每次增加的时候把多出的部分（橙色圈部分）和新加边的加上，这里作者选用的是后者。

这种做法可以推广到树上，做树上的“类区间”动态规划。

但是有个问题，在确定路径的时候，我们知道下一步要去哪里，所以我们不会将要去的地方算作冗余部分（上图橙色圈），但是树上就不一定了，这里有个简单的处理方法：将区间 $[l,r]$ 换成开区间 $(l,r)$，这样就好转移了，但又多了点细节，状态还要记录此时是否将端点选上了。

设状态 $f_{l,r,k,0/1,0/1}$ 表示现在 $l\sim r$ 被加入连通块，已经赋值了 $k$ 次，左端点为闭或开，右端点为闭或开时的答案。

转移依旧要考虑端点：

- 选冗余节点：

$$ f_{x,y,k+1,0/1,0/1}\gets f_{x,y,k,0/1,0/1} $$

- 选左右端点：

$$ f_{x,y,k+1,1,0/1}\gets f_{x,y,k,0,0/1}+a_{k+1},f_{x,y,k+1,0/1,1}\gets f_{x,y,k,0/1,0}+a_{k+1} $$

- 向左右拓展：

$$ f_{z,y,k+1,0,0/1}\gets f_{x,y,k,0,0/1}+a_{k+1},f_{x,y,k+1,0/1,0}\gets f_{x,y,k,0/1,0}+a_{k+1} $$

同时注意上述三个的顺序，具体看代码。

然后一些零碎的东西：

转移的顺序，这个不好搞，作者采用了一个比较笨的方法：暴力搜索出每一条路径同时记录 $sum$（见上文）和 $len$（路径长度），然后按 $len$ 从小到大排序，按 $len$ 大小枚举区间。

## 代码

```cpp
#include<bits/stdc++.h>
#define fs first
#define sc second
#define int long long
using namespace std;
inline int read(){
    char ch=getchar();int x=0;bool f=1;
    while(ch<'0'||'9'<ch){if(ch=='-')f=0;ch=getchar();}
    while('0'<=ch&&ch<='9'){x=(x<<1)+(x<<3)+ch-'0';ch=getchar();}
    return f?x:-x;
}
const int N=153;
struct edge{
    int nxt,v;
}ed[N<<1];
int en,first[N];
void add(int u,int v){
    ed[++en]={first[u],v};
    first[u]=en;
}
int n,a[N],siz[N][N],f[N][N][N][2][2];
void init(int u,int fa){
    siz[u][u]=1;
    for(int i=first[u];i;i=ed[i].nxt)
        if(ed[i].v!=fa)
            init(ed[i].v,u),siz[u][ed[i].v]=siz[ed[i].v][ed[i].v],siz[u][u]+=siz[ed[i].v][ed[i].v];
    siz[u][fa]=n+1-siz[u][u];
}
struct node{
    int x,y,fx,fy,sum;
    bool operator <(const node &a)const{
        if(a.x>x)return 1;
        else if(a.y>y)return 1;
        else return 0;
    }
};
vector<pair<int,node>>q;
void dfs(int x,int fx,int y,int fy,int len,int sum){
    if(len>1)q.push_back({len,{x,y,fx,fy,sum}});
    if(len==2)f[x][y][0][0][0]=0;
    for(int i=first[x];i;i=ed[i].nxt)
        if(ed[i].v!=fx)
            dfs(ed[i].v,x,y,fy,len+1,sum+n-siz[x][fx]-siz[x][ed[i].v]+(len>1));
}
void bfs(){
    for(auto IT:q){
        node it=IT.sc;
        int x=it.x,y=it.y,fx=it.fx,fy=it.fy,sum=it.sum;
        for(int k=0;k<n&&k<sum;k++)//拓展冗余边，可以无限消除，所以 k 从小到大转移，类似于完全背包
            f[x][y][k+1][0][0]=max(f[x][y][k+1][0][0],f[x][y][k][0][0]);
        for(int k=0;k<n;k++)
            f[x][y][k+1][1][0]=max(f[x][y][k+1][1][0],f[x][y][k][0][0]+a[k+1]),//[封口
            f[x][y][k+1][0][1]=max(f[x][y][k+1][0][1],f[x][y][k][0][0]+a[k+1]);//]封口
        for(int k=0;k<n&&k<sum+n+1-siz[x][fx];k++)//处理冗余边
            f[x][y][k+1][1][0]=max(f[x][y][k+1][1][0],f[x][y][k][1][0]);
        for(int k=0;k<n&&k<sum+n+1-siz[y][fy];k++)//处理冗余边
            f[x][y][k+1][0][1]=max(f[x][y][k+1][0][1],f[x][y][k][0][1]);
        for(int k=0;k<n;k++)
            f[x][y][k+1][1][1]=max(f[x][y][k+1][1][1],f[x][y][k][1][0]+a[k+1]),//[]封口
            f[x][y][k+1][1][1]=max(f[x][y][k+1][1][1],f[x][y][k][0][1]+a[k+1]);
        for(int k=0;k<n&&k<sum+n+2-siz[x][fx]+n-siz[y][fy];k++)//处理冗余边
            f[x][y][k+1][1][1]=max(f[x][y][k+1][1][1],f[x][y][k][1][1]);
        for(int i=first[y];i;i=ed[i].nxt)
            if(ed[i].v!=fy)
                for(int k=0;k<n;k++)
                    f[x][ed[i].v][k+1][0][0]=max(f[x][ed[i].v][k+1][0][0],f[x][y][k][0][0]+a[k+1]),//()扩展
                    f[x][ed[i].v][k+1][1][0]=max(f[x][ed[i].v][k+1][1][0],f[x][y][k][1][0]+a[k+1]);//[)扩展
        for(int i=first[x];i;i=ed[i].nxt)
            if(ed[i].v!=fx)
                for(int k=0;k<n;k++)
                    f[ed[i].v][y][k+1][0][0]=max(f[ed[i].v][y][k+1][0][0],f[x][y][k][0][0]+a[k+1]),//()扩展
                    f[ed[i].v][y][k+1][0][1]=max(f[ed[i].v][y][k+1][0][1],f[x][y][k][0][1]+a[k+1]);//(]扩展
    }
}
void Main(){
    n=read();en=0;
    for(int i=1;i<=n+1;i++)first[i]=0;
    for(int i=1;i<=n;i++)a[i]=read();
    for(int i=1;i<=n;i++){
        int u=read(),v=read();
        add(u,v);add(v,u);
    }
    if(n==1)return printf("%lld\n",a[1]),void();
    init(1,0);
    for(int u=1;u<=n+1;u++)
        for(int i=first[u];i;i=ed[i].nxt)
            dfs(ed[i].v,u,u,ed[i].v,1,0);
    sort(q.begin(),q.end(),[](pair<int,node>a,pair<int,node>b){return a.fs<b.fs;});
    bfs();q.clear();
    int ans=0;
    for(int u=1;u<=n+1;u++)
        for(int v=1;v<=n+1;v++){
            if(u!=v)ans=max(ans,f[u][v][n][1][1]);
            siz[u][v]=0;
            for(int k=0;k<=n;k++)
                f[u][v][k][0][0]=f[u][v][k][0][1]=f[u][v][k][1][0]=f[u][v][k][1][1]=-0x3f3f3f3f3f3f3f3f;
        }
    printf("%lld\n",ans);
}
signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    memset(f,-0x3f,sizeof(f));
    int T=read();
    while(T--)Main();
    return 0;
}
```
