假设 $(i,j)$ 的期望步数为 $E_{i,j}$，则我们有转移：

$$
E_{i,j} = \min(e_{i-1,j},e_{i,j-1},e_{i,j+1},e_{i+1,j}) + 1
$$

其中，如果 $(i,j)$ 这个格子为白色则 $e_{i,j} = \dfrac{\sum_{(i,j) \in S} E_{i,j}}{|S|}$，其中 $S$ 为白色格子集合；否则 $e_{i,j} = E_{i,j}$。

那么对于每一个 $E_{i,j}$，我们只有 $2$ 种情况：

- 走到最近的白色格子。
- 一直走黑色格子。

假设我们定义 $T = \dfrac{\sum_{(i,j) \in S} E_{i,j}}{|S|}$。对于白点，首先我们注意到其期望最大只能是 $T+2$，因为我可以先走出去再走回来。如果其存在一条只走右或下且只经过黑色即可到达 $(n,m)$，那么其有两种可能：找一个白点或者找直接走这条路径。

那么我们考虑枚举有多少个白点是直接走这条路径的：我们注意到我们肯定选距离最短的那些白点去走，其他的白点肯定还是找到一个白点然后走。所以我们就可以 $\mathrm O(n \log n)$ 解决这个问题。

```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
using namespace std;

const int maxn = 1e3 + 10;
const int inf = 1e18;
const int dx[] = {-1,1,0,0};
const int dy[] = {0,0,-1,1};
char ch[maxn][maxn];int ty[maxn][maxn];
int n,m,dis[maxn][maxn],mn[maxn][maxn];
pair<int,int> tmp[maxn * maxn];intz cnt;
void solve()
{
    cin >> n >> m;cnt = 0;
    for(int i = 1;i <= n;i++)cin >> ch[i] + 1;
    queue<pair<int,int>> q;
    for(int i = 1;i <= n;i++)
    {
        for(int j = 1;j <= m;j++)
        {
            if(ch[i][j] == 'C')mn[i][j] = inf;
            else mn[i][j] = 0,q.push({i,j});
        }
    }
    while(!q.empty())
    {
        pair<int,int> p = q.front();q.pop();
        for(int i = 0;i < 4;i++)
        {
            int x = p.fi + dx[i],y = p.se + dy[i];
            if(x < 1 || x > n || y < 1 || y > m)continue;
            if(mn[x][y] > mn[p.fi][p.se] + 1)q.push({x,y}),mn[x][y] = mn[p.fi][p.se] + 1;
        }
    }
    for(int i = 1;i <= n;i++)for(int j = 1;j <= m;j++)dis[i][j] = inf;dis[n][m] = 0;q.push({n,m});
    while(!q.empty())
    {
        pair<int,int> p = q.front();q.pop();
        for(int i = 0;i < 4;i++)
        {
            int x = p.fi + dx[i],y = p.se + dy[i];
            if(x < 1 || x > n || y < 1 || y > m)continue;
            if(dis[x][y] > dis[p.fi][p.se] + 1)
            {
                dis[x][y] = dis[p.fi][p.se] + 1;
                if(ch[x][y] == 'C')q.push({x,y});
                else tmp[++cnt] = {x,y};
            }
        }
    }
    int sum = 0,num = 0;
    for(int i = 1;i <= n;i++)
    {
        for(int j = 1;j <= m;j++)
        {
            if(ch[i][j] != 'B')continue;
            ty[i][j] = 2;
            for(int k = 0;k < 4;k++)
            {
                int nx = i + dx[k],ny = j + dy[k];
                if(nx < 1 || ny < 1 || nx > n || ny > m)continue;
                if(ch[nx][ny] == 'B')ty[i][j] = 1;
            }
            sum += ty[i][j];num++;
        }
    }
    sort(tmp + 1,tmp + cnt + 1,[&](pair<int,int> a,pair<int,int> b){return (dis[a.fi][a.se] != dis[b.fi][b.se] ? dis[a.fi][a.se] < dis[b.fi][b.se] : ty[a.fi][a.se] > ty[b.fi][b.se]);});
    int S1 = inf,S2 = 1,pre = 0;
    for(int i = 1;i <= cnt;i++)
    {
        // cout << tmp[i].fi << " " << tmp[i].se << ' ' << dis[tmp[i].fi][tmp[i].se] << ' ' << ty[tmp[i].fi][tmp[i].se] << ' ' << ch[tmp[i].fi][tmp[i].se] << '\n';
        sum -= ty[tmp[i].fi][tmp[i].se];pre += dis[tmp[i].fi][tmp[i].se];
        // cout << sum << " " << pre << " " << i << '\n';
        if(S1 * i > S2 * (sum + pre))S1 = sum + pre,S2 = i;
    }
    int tmp = __gcd(S1,S2);S1 /= tmp;S2 /= tmp;
    if(dis[1][1] == inf)cout << S1 + S2 * mn[1][1] << "/" << S2 << '\n';
    else
    {
        if((n + m - 2) * S2 < S1 + S2 * mn[1][1])cout << n + m - 2 << "/1" << '\n';
        else cout << S1 + S2 * mn[1][1] << "/" << S2 << '\n';
    }
}
signed main(){int T;cin >> T;while(T--)solve();}
```
