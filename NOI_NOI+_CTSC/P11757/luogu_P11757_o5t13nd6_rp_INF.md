第一篇紫题题解！祝点赞的 OIer 们 CSP & NOIP 一等！

题意比较简单，不讲。

你考虑新加的城市，对原图的最短路有没有影响？

显然是没有影响的，因为有三角形不等式，你经过新加的城市一定不优于只经过连接这个城市的两个城市。

所以考虑把所有询问全部离线下来，先把整个图建好，然后使用 dijkstra 算法一个一个去回答询问。

但是时间复杂度太大，足足有 $O(n^2\log n)$，直接获得 $30$ 分。

所以我们需要找到一些其他特殊性质帮助求解。

发现每新加一个城市，其连接的两个城市必然直接相连。所以考虑将边转化成点，将点转化成边。

例如样例 $1$ 的原图若不考虑坐标长这样：![](https://cdn.luogu.com.cn/upload/image_hosting/yx0cjf2s.webp)我们容易发现并证明，转化后的图一定是棵树，其中原图中第一条边为根结点。我们称现图为转化后的图。

我们先把原图上的某点记录一个值，表示它在现图中第一次出现的结点编号。

对于询问操作，考虑先按上面的方法找到它们在现图中的点。然后考虑倍增求得答案，显然时间上可以通过。

对于每条现图中的边，其边权为一个 $2\times 2$ 的矩阵，第一行表示边上靠根结点的树结点的第一个原图结点与另外一个树结点的两个原图结点的距离。第二行同理。

看不懂吗，用第一条现图中的边表示一下，其边权为：

$$
\begin{bmatrix} 0 & 3 \\ 4 & 5 \end{bmatrix}
$$

所以这样的矩阵的乘法需要修改，具体为：

```cpp
struct matrix{
    double w[2][2];
    matrix operator*(const matrix &b){
        matrix res;res.clear();
        for(int k=0;k<2;++k)
            for(int i=0;i<2;++i)
                for(int j=0;j<2;++j)
                    res.w[i][j]=min(res.w[i][j],w[i][k]+b.w[k][j]);
        return res;
    }
};
```

因为你从一个原图结点走到另一个结点，有多种走法，每种走法之间肯定取最小，每种走法中每一步是求和的。

因为这个矩阵乘法满足结合律，所以就这样可以倍增求 LCA，用倍增求解答案了。

注意点：

- 注意乘法顺序统一，因为这个矩阵乘法还是不满足交换律。
- 在倍增到最后一步时，不要先急着走完，要先判一下是否已经有相同的原结点，如果有，可能走完还不优。
- 两个方向的倍增结果合并时，需要将一个结果矩阵转置。
- 当查询的两个原图点是 $1$ 和 $2$ 时，必须特判。

注意这种矩阵乘法的单位矩阵如下：

$$
\begin{bmatrix} 0 & +\infty \\ +\infty & 0 \end{bmatrix}
$$

时空复杂度：均为 $O(n\log n)$，可过。

因此，最终代码如下：

:::success[正确代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define inf 1e20
struct point{double x,y;int id;}city[233333];
inline double dist(point a,point b){
    return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));
}
struct matrix{
    double w[2][2];
    void clear(){w[0][0]=w[0][1]=w[1][0]=w[1][1]=inf;}
    void init(){clear();w[0][0]=w[1][1]=0;}
    matrix operator*(const matrix &b){
        matrix res;res.clear();
        for(int i=0;i<2;++i)
            for(int k=0;k<2;++k)
                for(int j=0;j<2;++j)
                    res.w[i][j]=min(res.w[i][j],w[i][k]+b.w[k][j]);
        return res;
    }
}g[233333][19];
map<pair<int,int>,int>mp;
struct node{int bg,ed;}t[233333];
struct quest{int u,v;}q[233333];
inline matrix turn(matrix x){swap(x.w[0][1],x.w[1][0]);return x;}
inline matrix make(node u,node v){
    matrix res;
    res.w[0][0]=dist(city[u.bg],city[v.bg]);
    res.w[0][1]=dist(city[u.bg],city[v.ed]);
    res.w[1][0]=dist(city[u.ed],city[v.bg]);
    res.w[1][1]=dist(city[u.ed],city[v.ed]);
    return res;
}
int _,n=1,cntq,m=2,f[233333][19],dep[233333];
//n为现图点数，m为原图点数，_为操作数，cntq为询问数。
vector<int>tree[233333];
void init(int now,int fa){
    dep[now]=dep[fa]+1;f[now][0]=fa;
    g[now][0]=make(t[fa],t[now]);
    for(int i=1;i<19;++i){
        f[now][i]=f[f[now][i-1]][i-1];
        g[now][i]=g[f[now][i-1]][i-1]*g[now][i-1];
    }
    for(int i=0;i<tree[now].size();++i){
        int son=tree[now][i];
        if(son!=fa)init(son,now);
    }
}
inline matrix LCA(int u,int v){
    matrix res;res.init();
    if(u==v)return res;
    if(dep[u]<dep[v])swap(u,v);
    for(int i=18;~i;--i)
        if(dep[f[u][i]]>=dep[v])
            res=g[u][i]*res,u=f[u][i];
    if(u==v)return res;
    matrix res2;res2.init();
    for(int i=18;~i;--i)
        if(f[u][i]!=f[v][i])
            res=g[u][i]*res,res2=g[v][i]*res2,u=f[u][i],v=f[v][i];
    return turn(g[v][0]*res2)*g[u][0]*res;
}
inline double getans(quest x){
    if(x.u==x.v)return 0;
    if(x.u>x.v)swap(x.u,x.v);
    if(x.u==1&&x.v==2)return dist(city[1],city[2]);
    if(x.u==1)return LCA(1,city[x.v].id).w[0][1];
    //在我的写法中，有一个原图点为1也需要特判。
    int u=city[x.u].id,v=city[x.v].id;
    matrix res;res.init();
    if(u==v)return res.w[1][1];
    if(dep[u]<dep[v])swap(u,v);
    for(int i=18;~i;--i)
        if(dep[f[u][i]]>=dep[v])
            res=g[u][i]*res,u=f[u][i];
    if(u==v)return res.w[1][1];
    matrix res2;res2.init();double ans=inf;
    for(int i=18;~i;--i)
        if(f[u][i]!=f[v][i])
            res=g[u][i]*res,res2=g[v][i]*res2,u=f[u][i],v=f[v][i];
    if(t[u].ed==t[v].ed)ans=res.w[1][1]+res2.w[1][1];
    return min((turn(g[v][0]*res2)*g[u][0]*res).w[1][1],ans);
}
int main(){
    double __,___,____,_____;t[1]=(node){1,2};mp[make_pair(1,2)]=1;
    scanf("%lf%lf%lf%lf%d",&__,&___,&____,&_____,&_);
    city[1]=(point){__,___,0};city[2]=(point){____,_____,1};
    while(_--){
        char ch;scanf(" %c",&ch);
        if(ch=='d'){
            int u,v;city[++m].id=++n;
            scanf("%lf%lf%d%d",&city[m].x,&city[m].y,&u,&v);
            if(u>v)swap(u,v);
            t[n]=(node){u,m};mp[make_pair(u,m)]=n;
            tree[mp[make_pair(u,v)]].push_back(n);
            t[++n]=(node){v,m};mp[make_pair(v,m)]=n;
            tree[mp[make_pair(u,v)]].push_back(n);
        }else ++cntq,scanf("%d%d",&q[cntq].u,&q[cntq].v);
    }
    init(1,0);for(int i=1;i<=cntq;++i)printf("%.6lf\n",getans(q[i]));
}//学习题解为荣，抄袭题解可耻
```
:::
