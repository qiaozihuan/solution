### 思路
考虑建立 $k$ 棵森林，对于所有 $m$ 条边，在这些森林中出现且仅出现一次。当一个点对同时在这 $k$ 棵森林上都联通时则一定是一个合法点对，否则则一定不是。

因为这 $k$ 棵森林的边在原边集中互不相同，所以如果有一个点对在这 $k$ 棵森林中都联通，则一定存在 $k$ 条路径，这是显然的；又因为它们无环，所以如果两个点在原图中有大于等于 $k$ 条路径，所以一棵森林里最多只存在一条路径，且 $k$ 条路径一定会刚好放在 $k$ 棵森林里（因为 $k-1$ 个森林装不下 $k$ 条路径，必有一个有环）。

实现其实非常简单。

假设每次放边放在最靠前的可以容纳的森林里。

则每次增加边后一定还是对任意两点的连通性保持单调。

所以可以二分。

可以用并查集维护联通性。

然后在最后输出的时候也可以在第 $k$ 棵树中寻找相连的点。

存储可以用 `vector` 或用数组开 $k\times n$ 背处理（注意这种方法可能要多开打几倍）。
### 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=500005;
struct T
{
    int ne,to;
}e[2*N];
int he[N],idx,fa[N],d[N],fat[N];
int find(int x)//并查集
{
    if(x==fa[x])return x;
    return fa[x]=find(fa[x]);
}
void dfs(int x,int fa)//处理已知答案为u,v的情况下求出一条路径的长度，在从v往上走找链
{
    d[x]=d[fa]+1;
    fat[x]=fa;
    for(int i=he[x];i;i=e[i].ne)
    {
        int y=e[i].to;
        if(y==fa)continue;
        dfs(y,x);
    }
}
void add(int x,int y)
{
    e[++idx].ne=he[x];
    e[idx].to=y;
    he[x]=idx;
}
void run()
{
    int n,m;
    cin>>n>>m;
    int k=(m+n-2)/(n-1);
    for(int i=1;i<=n*(k+1);i++)fa[i]=i;
    for(int i=1;i<=m;i++)
    {
        int x,y;
        cin>>x>>y;
        int l=0,r=k,mid;
        while(l<r)
        {
            mid=(l+r)>>1;
            if(find(x+mid*n)==find(y+mid*n))l=mid+1;
            else r=mid;
        }
        fa[find(x+l*n)]=find(y+l*n);
        add(x+l*n,y+l*n);
        add(y+l*n,x+l*n);
    }
    bool flag=0;
    for(int i=(k-1)*n+1;i<k*n;i++)
    {
        if(he[i])//找到一条直接相连的边就可以输出了
        {
            int x=i-(k-1)*n,y=e[he[i]].to-(k-1)*n;
            cout<<x<<' '<<y<<'\n';
            for(int j=0;j<k;j++)
            {
                dfs(y+j*n,0);
                cout<<d[x+j*n]<<' ';
                for(int p=x+j*n;p;p=fat[p])
                    cout<<p-j*n<<' ';
                cout<<'\n';
            }
            flag=1;
            break;
        }
    }
    if(!flag)cout<<"-1\n";
    for(int i=1;i<=n*(k+1);i++)he[i]=0;//数组清空
    idx=0;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int T;
    cin>>T;
    while(T--)
    {
        run();
    }
    return 0;
}
```
