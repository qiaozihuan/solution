博弈论题，首先你需要知道 SG 函数是什么，[链接](https://blog.csdn.net/m0_73693552/article/details/158834346)。

然后我们可以对一个子矩阵计算它的 SG 函数。根据上面 SG 函数的计算方式，一个子矩阵可以通过放置一个菌落，然后菌落会左右移动或者上下移动把整个矩阵切成两个不相干的子矩阵，该放置方式的 SG 值即为两个子矩阵 SG 值的异或和。然后我们发现有多种放置方式，包括放置不同的菌落。这里不同的放置方式并不是相互独立的，因此整个子矩阵的 SG 值就是所有放置方式 SG 值的 mex 值。

然后注意一个子矩阵可能会被访问很多次，加一个记忆化就行了。

输出方案个数就简单了。根据 SG 函数的定义，当 SG 值不等于 $0$ 是为必胜态，它至少能转移到一种必败态。因此我们直接计算放置菌落后得到的两个子矩阵的 SG 值的异或和是否恰好为 $0$ 即可，因为异或和为 $0$ 就相当于转移到了必败态。

mex 最大只会有 $29$，因此开 $30$ 就足够了，注意特判一下过大的 SG 值避免爆空间。

复杂度是 $\mathcal{O}(n^6)$，但显然对于规模很小的子问题常数会特别小，于是就能冲过。

:::success[代码]
```cpp
#include <iostream>
#include <cstring>
using namespace std;
int T,n,m,cnt,tot;
char a[26][26];
int sg[18][18][18][18];
int vis[18][18][18][18];
int dfs(int x,int y,int x2,int y2)
{
    if(vis[x][y][x2][y2] != -1)return sg[x][y][x2][y2];
    if(x > x2 || y > y2)return 0;
    vis[x][y][x2][y2] = 1;
    int get_mx[30];
    for(int i = 0;i <= 29;i ++)get_mx[i] = 0;
    for(int i = x;i <= x2;i ++)
    {
        int ct = 0;
        for(int j = y;j <= y2;j ++)ct += (a[i][j] == '#');
        if(ct)continue ;
        for(int j = y;j <= y2;j ++)
        {
            int Sg = (dfs(x,y,i - 1,y2) ^ dfs(i + 1,y,x2,y2));
            if(Sg <= 29)get_mx[Sg] ++;
            if(Sg == 0 && x == 1 && y == 1 && x2 == n && y2 == m)cnt ++;
        }
    }
    for(int j = y;j <= y2;j ++)
    {
        int ct = 0;
        for(int i = x;i <= x2;i ++)ct += (a[i][j] == '#');
        if(ct)continue ;
        for(int i = x;i <= x2;i ++)
        {
            int Sg = (dfs(x,y,x2,j - 1) ^ dfs(x,j + 1,x2,y2));
            if(Sg <= 29)get_mx[Sg] ++;
            if(Sg == 0 && x == 1 && y == 1 && x2 == n && y2 == m)cnt ++;
        }
    }
    int trsg = 0;
    while(get_mx[trsg])trsg ++;
    sg[x][y][x2][y2] = trsg;
    return trsg;
}
void solve()
{
    cnt = 0;
    memset(vis,-1,sizeof(vis));
    cin >> n >> m;
    for(int i = 1;i <= n;i ++)
        for(int j = 1;j <= m;j ++)cin >> a[i][j];
    dfs(1,1,n,m);
    cout << "Case #" << ++tot << ": " << cnt << '\n';
}
int main()
{
    cin >> T;
    while(T --)solve();
}
```
:::
