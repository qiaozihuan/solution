## 题目大意
初始有两颗星辰和一条连接它们的光轨。  
支持两种操作：
* `d`：在已有的一条光轨两端之间新增一个星辰，并把它连接到这两个端点。
* `u`：询问两个星辰之间的最短路径长度。

$q \le 10^5$。
## Solution
首先我们发现每次加都是加了一个三角形，于是我们考虑边转点，然后就形成了一个树形结构。  
对于一条边上两个点到其它点的最短路，可以用矩阵的 $\min +$ 卷积实现。  
然后我们就可以动态维护树上倍增了。  
时间复杂度 $O(q \log q)$，由于有矩阵，常数巨大。
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define uni unsigned int
#define ull unsigned long long
#define lll __int128
#define ld double
#define pb push_back
#define mk make_pair
#define ppcnt __builtin_popcount
const ll inf=0x3f3f3f3f3f3f3f3f;
ll read()
{
    ll k=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k*f;
}
char readc()
{
    char c=getchar();
    while(c!='d'&&c!='u')c=getchar();
    return c;
}
struct Mat
{
    ld a[2][2];
}mat[20][200010];
Mat operator* (Mat x,Mat y)
{
    Mat res;
    res.a[0][0]=res.a[0][1]=res.a[1][0]=res.a[1][1]=inf;
    for(int i=0;i<2;++i)
        for(int j=0;j<2;++j)
            for(int k=0;k<2;++k)
                res.a[i][j]=min(res.a[i][j],x.a[i][k]+y.a[k][j]);
    return res;
}
int n,q,x[100010],y[100010];
int nodeid[200010][2],edgeid[100010][2],cnt;
map<pair<int,int>,int> mp;
int dep[200010],fa[20][200010];
ld w(int id1,int id2){return sqrtl(1ll*(x[id1]-x[id2])*(x[id1]-x[id2])+1ll*(y[id1]-y[id2])*(y[id1]-y[id2]));}
void udpata(int id,int fat,int id1,int id2)
{
    fa[0][id]=fat;
    mp[mk(id1,id2)]=id;
    nodeid[id][0]=id1,nodeid[id][1]=id2;
    dep[id]=dep[fat]+1;
    for(int i=0;i<2;i++)
        for(int j=0;j<2;j++) 
            mat[0][id].a[i][j]=w(nodeid[id][i],nodeid[fat][j]);
    for(int j=1;j<=19;j++)
    {
        fa[j][id]=fa[j-1][fa[j-1][id]];
        if(fa[j-1][id])mat[j][id]=mat[j-1][id]*mat[j-1][fa[j-1][id]];
    }
}
ld query(int x,int y,int s,int t)
{
    if(!x||!y)return inf;
    if(dep[x]<dep[y])swap(x,y),swap(s,t);
    Mat matx,maty,MAT;
    matx.a[0][0]=matx.a[1][1]=maty.a[0][0]=maty.a[1][1]=0;
    matx.a[0][1]=matx.a[1][0]=w(nodeid[x][0],nodeid[x][1]);
    maty.a[0][1]=maty.a[1][0]=w(nodeid[y][0],nodeid[y][1]);
    for(int i=19;i>=0;i--)
    {
        if(dep[fa[i][x]]>=dep[y])
        {
            MAT.a[0][0]=matx.a[0][0];
            MAT.a[0][1]=matx.a[0][1];
            MAT.a[1][0]=matx.a[1][0];
            MAT.a[1][1]=matx.a[1][1];
            matx=MAT*mat[i][x];
            x=fa[i][x];
        }
    }
    if(x==y)return matx.a[s][t];
    for(int i=19;i>=0;i--)
    {
        if(fa[i][x]!=fa[i][y])
        {
            MAT.a[0][0]=matx.a[0][0];
            MAT.a[0][1]=matx.a[0][1];
            MAT.a[1][0]=matx.a[1][0];
            MAT.a[1][1]=matx.a[1][1];
            matx=MAT*mat[i][x];
            MAT.a[0][0]=maty.a[0][0];
            MAT.a[0][1]=maty.a[0][1];
            MAT.a[1][0]=maty.a[1][0];
            MAT.a[1][1]=maty.a[1][1];
            maty=MAT*mat[i][y];
            x=fa[i][x],y=fa[i][y];
        }
    }
    ld res=inf;
    for(int i=0;i<2;i++)
        for(int j=0;j<2;j++)
            if(nodeid[x][i]==nodeid[y][j])
                res=min(res,matx.a[s][i]+maty.a[t][j]);
    MAT.a[0][0]=matx.a[0][0];
    MAT.a[0][1]=matx.a[0][1];
    MAT.a[1][0]=matx.a[1][0];
    MAT.a[1][1]=matx.a[1][1];
    matx=MAT*mat[0][x];
    MAT.a[0][0]=maty.a[0][0];
    MAT.a[0][1]=maty.a[0][1];
    MAT.a[1][0]=maty.a[1][0];
    MAT.a[1][1]=maty.a[1][1];
    maty=MAT*mat[0][y];
    res=min({res,matx.a[s][0]+maty.a[t][0],matx.a[s][1]+maty.a[t][1]});
    return res;
}
int main()
{
    //freopen("star.in","r",stdin);
    //freopen("star.out","w",stdout);
    std::ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cout<<fixed<<setprecision(10);
    for(int i=0;i<=19;++i)for(int j=0;j<=200000;++j)mat[i][j].a[0][0]=mat[i][j].a[0][1]=mat[i][j].a[1][0]=mat[i][j].a[1][1]=inf;
    n=2;
    x[1]=read(),y[1]=read(),x[2]=read(),y[2]=read(),q=read();
    nodeid[1][0]=1,nodeid[1][1]=2;
    edgeid[1][0]=edgeid[1][1]=edgeid[2][0]=edgeid[2][1]=1;
    mp[mk(1,2)]=1;
    dep[1]=1;
    cnt=1;
    while(q--)
    {
        char op=readc();
        if(op=='d')
        {
            n++;
            x[n]=read(),y[n]=read();
            int id1=read(),id2=read();
            udpata(++cnt,mp[mk(min(id1,id2),max(id1,id2))],id1,n);
            udpata(++cnt,mp[mk(min(id1,id2),max(id1,id2))],id2,n);
            edgeid[n][0]=cnt-1,edgeid[n][1]=cnt;
        }
        else
        {
            int u=read(),v=read();
            ld ans=inf;
            for(int i=0;i<2;i++)
                for(int j=0;j<2;j++)
                    ans=min(ans,query(edgeid[u][i],edgeid[v][j],nodeid[edgeid[u][i]][1]==u,nodeid[edgeid[v][j]][1]==v));
            cout<<ans<<'\n';
        }
    }
    return 0;
}
```
