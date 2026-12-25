对于此题，我们不难想到，维护所有路径，考虑如果堵上一个格子对于我们可到达的路径有什么影响，但这是不好维护的，于是我们又想到只维护上下两条路径，这样如果询问直接询问在两条路径的交集上就是肯定不行的。

所以考虑开两个 `set` 来维护所经过的点，对于不在路径上的点，直接加即可，如果在路径上，我们直接从那个点开始 `dfs` 然后找到在原路径上的一个点，因为原路径上一定是最上/下的，因为每个点最多添加删除一次，时间复杂度约为 $\mathcal{O}(nm \log (nm))$。

具体的，我们有一个转化，对于这上下两条路径，我们是不好存储的（其实不一定）那么我们观察一下题目，不难注意到事实上我们只能走右或者上，即 $(x,y)$ 是单调不降的，那么不妨考虑记录 $pos_{f,x+y}$，$f$ 为上路径或者下路径，而 $x+y$ 即为坐标之和，存储 $(x,y)$ 或者映射为一个数，而这样有什么好处呢？

我们在添加一次家具后，删除的点一定在 `set` 里是段连续的区间，因为我们 `set` 只存了这个点的细腻而我们这样做，因为每个 $pos_{f,x+y}$ 一定是按顺序的，所以我们直接在 `dfs` 时记录从哪个点开始删，删到哪个点，就可以通过这个数组直接删除了。而且这个数组还可以帮我们枚举前驱。特别的我们 `dfs` 找 $(x,y)$ 的某个前驱能不能接上某个后续时，不行的点直接永久标记因为这次不行下次肯定是不行的。

:::success[[Ac Code](https://www.luogu.com.cn/record/289979557)]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc _getchar_nolock
#define pc _putchar_nolock
#endif
#define int long long
#define _ read<int>()
#define rint register int
inline bool blank(const char &x)
{
    return !(x^13)||!(x^9)||!(x^32)||!(x^10);
}
template<class T>inline T read()
{
    T r=0,f=1;char c=gc();
    while(!isdigit(c))
    {
        if(c=='-') f=-1;
        c=gc();
    }
    while(isdigit(c)) r=(r<<1)+(r<<3)+(c^48),c=gc();
    return f*r;
}
inline void out(rint x)
{
    if(x<0) pc('-'),x=-x;
    if(x<10) pc(x+'0');
    else out(x/10),pc(x%10+'0');
}
inline void read(char &x)
{
    for(x=gc();(x^-1)&&blank(x);x=gc());
}
const int N=1005;
set<int>l[2],p[2];
bitset<N>a[N],die[2][N],vis[N];
int pos[2][N<<1],cut,join;
vector<pair<int,int>>np;
int dx[2][4]={{0,1},{1,0}},dy[2][4]={{1,0},{0,1}},n,m;
inline int z(rint x,rint y)
{
    return x*(m+1)+y;
}
inline bool dfs(rint x,rint y,bool f)
{
    if(x==n&&y==m)
    {
        p[f]=l[f];
        return 1;
    }
    vis[x][y]=1;
    for(rint k=0;k<2;++k)
    {
        rint xx=x+dx[f][k],yy=y+dy[f][k];
        if(xx<1||yy<1||xx>n||yy>m) continue;
        if(a[xx][yy]||vis[xx][yy]) continue;
        l[f].insert(z(xx,yy));
        if(dfs(xx,yy,f)) return 1;
        l[f].erase(z(xx,yy));
    }
    return 0;
}
inline bool dfs1(rint x,rint y,bool f)
{
    for(rint k=0;k<2;++k)
    {
        rint xx=x+dx[f][k],yy=y+dy[f][k];
        if(xx<1||xx>n||yy<1||yy>m) continue;
        if(a[xx][yy]||die[f][xx][yy]) continue;
        if(xx+yy>cut&&p[f].find(z(xx,yy))!=p[f].end()) 
        {
            np.push_back({xx,yy});
            join=xx+yy;return 1;
        }
        np.push_back({xx,yy});
        if(dfs1(xx,yy,f)) return 1;
        np.pop_back();
    }
    die[f][x][y]=1;
    return 0;
}
signed main()
{
    n=_,m=_;
    for(rint i=1;i<=n;++i)
    {
        for(rint j=1;j<=m;++j)
        {
            a[i][j]=_;
        }
    }
    l[0].insert(z(1,1));l[1].insert(z(1,1));
    dfs(1,1,0);memset(vis,0,sizeof(vis));dfs(1,1,1);
    for(rint i=0;i<=1;++i)
    {
        for(auto id:p[i])
        {
            rint x=id/(m+1),y=id%(m+1);
            pos[i][x+y]=id;
        }
    }
    rint q=_;
    while(q--)
    {
        rint x=_,y=_;
        if(p[0].find(z(x,y))!=p[0].end()&&p[1].find(z(x,y))!=p[1].end()){puts("0");continue;}
        puts("1");a[x][y]=1;
        if(p[1].find(z(x,y))==p[1].end()&&p[0].find(z(x,y))==p[0].end()) continue;
        bool f=0;
        if(p[1].find(z(x,y))!=p[1].end()) f=1;
        rint pre=pos[f][x+y-1],sd=-1,xx=pre/(m+1),yy=pre%(m+1);
        np.clear();cut=x+y,join=0;
        for(rint d=cut-1;d>=2;--d)
        {
            int pre=pos[f][d];
            int xx=pre/(m+1),yy=pre%(m+1);
            np.clear();join=0;
            if(dfs1(xx,yy,f))
            {
                sd=d;break;
            }
        }
        for(rint d=sd+1;d<join;++d)
        {
            rint xx=pos[f][d]/(m+1),yy=pos[f][d]%(m+1);
            p[f].erase(pos[f][d]);
            die[f][xx][yy]=1;
            pos[f][d]=0;
        }
        for(auto [x,y]:np)
        {
            p[f].insert(z(x,y));
            pos[f][x+y]=z(x,y);
            die[f][x][y]=0;
        }

    }
    return 0;
}
```
:::
