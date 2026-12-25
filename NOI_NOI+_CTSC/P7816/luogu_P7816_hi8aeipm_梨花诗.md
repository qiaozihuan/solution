其实根本不需要欧拉回路。

这个题是比 P15869 要简单一点的，我们首先对于一个点的所有邻边考虑配对，如果你可以把边权为 $2$ 的都内部配对，$1$ 的也内部配对，那么这个点的权值就是 $0$ 对吧。

现在题目保证了每个点的邻边权值和是奇数，所以 $1$ 边权的边的个数一定也是奇数，所以肯定是不能完全匹配的，我们先 $1$ 内部匹配会剩下一个。

那么我们考虑 $2$ 边权的边的数量，如果是偶数，那么这个点最终会剩下一个 $1$ 的边，如果是奇数这个点只会有一对 $(1, 2)$ 边权不对等的情况，后者是好的我们正需如此。

对于前者在图上会形成若干个链，我们找到链头顺着走即可，对于后者在图上会形成若干个环，我们随意找环上的点顺着走即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
const int N = 1e6 + 10;
const int M = 6e6 + 10;
const int inf = 1e9;
vector< pair<int,int> > v[N][2];
pair<int,int> e[M];
bool vs[M]; int mac[M]; bool ans[M];
void walk(int h)
{
    while(h && !vs[h >> 1])
    {
        int id = h >> 1; vs[id] = true;
        ans[id] = h & 1;
        h = mac[h ^ 1];
    }
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    int n, m; cin>>n>>m;
    rep(i,1,m)
    {
        int x,y,z;cin>>x>>y>>z; z--;
        e[i<<1] = {x, y}, e[i<<1|1]={y, x};
        v[x][z].push_back({y, i*2}), v[y][z].push_back({x, i<<1|1});
    }
    rep(i,1,n)
    {
        int c1=v[i][0].size(),c2=v[i][1].size();
        {
        int l=0,r=c1-2;
        while(l<=r)
        {
            int x=v[i][0][l].second,y=v[i][0][r].second;
            mac[x]=y,mac[y]=x;
            l++,r--;
        }
        }
        if(c2&1)
        {
            int l=0, r=c2-2;
            while(l<=r)
            {
                int x=v[i][1][l].second,y=v[i][1][r].second;
                mac[x]=y,mac[y]=x;
                l++,r--;
            }
            int x=v[i][1][c2-1].second, y=v[i][0][c1-1].second;
            mac[x]=y,mac[y]=x;
        }
        else
        {
            int l=0, r=c2-1;
            while(l<=r)
            {
                int x=v[i][1][l].second,y=v[i][1][r].second;
                mac[x]=y,mac[y]=x;
                l++,r--;
            }  
        }
    }
    for(int h = 2; h <= (m << 1) + 1; h++)
    {
        if(mac[h] == 0 && !vs[h >> 1]) walk(h);
    }
    rep(i, 1, m)
    {
        if(!vs[i]) walk(i << 1);
    }
    rep(i,1,m)cout<<ans[i];
    return 0;
}
```
