比较套路的题。

我们维护两条路径 $path_{high},path_{low}$，其中 $path_{high}$ 在地图最上方（即前期尽可能往右走），$path_{low}$在最下方（前期尽可能往下走）。

那么，如果一个新的障碍物放在了 $path_{high},path_{low}$ 的交集上，那肯定会把所有路径全堵上，也就是不合法；反之就是合法的。

考虑怎么动态维护这两条路径。

在不断加障碍物的过程中，$path_{high}$ 只会不断向下移，$path_{low}$ 只会上移，所以这个过程是均摊 $\Theta(nm)$ 的。

具体地，以 $path_{high}$ 为例。如果某个位置 $(x,y)$ 在 $path_{high}$ 上，不断枚举 $(x,y)$ 之前的位置 $(x',y')$，再跑 dfs。如果能在不经过 $(x,y)$ 的情况下与 $(x,y)$ 后面的某个点 $(x'',y'')$ 连上，就把 $(x',y'),(x'',y'')$ 连起来；反之 $(x',y')$ 就不能再走了，因为只会到死胡同。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=1005;
int n,m,Q,a[N][N],vhigh[N][N],vlow[N][N];
vector<pii>e;
bool dfs_high(int x,int y){
    e.push_back({x,y});
    if (vhigh[x][y]||(x==n&&y==m))
        return 1;
    if (y<m&&!a[x][y+1]&&dfs_high(x,y+1))
        return 1;
    if (y<m)
        a[x][y+1]=1;
    if (x<n&&!a[x+1][y]&&dfs_high(x+1,y))
        return 1;
    if (x<n)
        a[x+1][y]=1;
    e.pop_back();
    return 0;
}
bool dfs_low(int x,int y){
    e.push_back({x,y});
    if (vlow[x][y]||(x==n&&y==m))
        return 1;
    if (x<n&&!a[x+1][y]&&dfs_low(x+1,y))
        return 1;
    a[x+1][y]=1;
    if (y<m&&!a[x][y+1]&&dfs_low(x,y+1))
        return 1;
    a[x][y+1]=1;
    e.pop_back();
    return 0;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    fo(i,1,n)
        fo(j,1,m)
            cin>>a[i][j];
    dfs_high(1,1);
    for (auto i:e)
        vhigh[i.fr][i.sc]=1;
    e.clear();
    dfs_low(1,1);
    for (auto i:e)
        vlow[i.fr][i.sc]=1;
    cin>>Q;
    while (Q--){
        int x,y;
        cin>>x>>y;
        if (vhigh[x][y]&&vlow[x][y]){
            cout<<"0\n";
            continue;
        }
        cout<<"1\n";
        if (a[x][y]==1)
            continue;
        a[x][y]=1;
        if (vhigh[x][y]){
            vhigh[x][y]=0;
            int lx=x,ly=y;
            while (1){
                if (vhigh[lx-1][ly])
                    lx--;
                else ly--;
                e.clear();
                vhigh[lx][ly]=0;
                if (dfs_high(lx,ly)){
                    int tx=e.back().fr,ty=e.back().sc;
                    while (tx!=x||ty!=y){
                        if (vhigh[tx-1][ty]||(tx-1==x&&ty==y))
                            tx--;
                        else ty--;
                        vhigh[tx][ty]=0;
                    }
                    for (auto i:e)
                        vhigh[i.fr][i.sc]=1;
                    break;
                }
                else a[lx][ly]=1;
            }
        }
        if (vlow[x][y]){
            vlow[x][y]=0;
            int lx=x,ly=y;
            while (1){
                if (vlow[lx-1][ly])
                    lx--;
                else ly--;
                e.clear();
                vlow[lx][ly]=0;
                if (dfs_low(lx,ly)){
                    int tx=e.back().fr,ty=e.back().sc;
                    while (tx!=x||ty!=y){
                        if (vlow[tx-1][ty]||(tx-1==x&&ty==y))
                            tx--;
                        else ty--;
                        vlow[tx][ty]=0;
                    }
                    for (auto i:e)
                        vlow[i.fr][i.sc]=1;
                    break;
                }
                else a[lx][ly]=1;
            }
        }
    }
    return 0;
}
/*
0 . 0 . 1 . 0
0 0 0 0 1 0 0
0 0 # 1 0 . 0
0 1 0 0 0 0 0
0 0 1 . 0 0 0
0 0 1 0 0 0 .
0 . 1 0 0 0 0
*/
```
