noip 模拟赛放了这题，第一次切期望题故打出疑似题解区最唐做法。

蒟蒻看到期望就头疼。先丢开期望，想想聪明的魔法少女会怎么走。容易想到她只有两种走法：不经过黑格的情况下直接到终点，或者是走到一个最近的白格开始传送。走法一是好算的，记作 $step_1$。对于走法二，先预处理出起点到最近白格距离 $pos$。

直接考虑走法二，当魔法少女已经传送到某一白格上时，容易发现同样只有两种情况：只走黑格以最短路直接走到终点，或是用最小步数走回一个白格接着传送，再度踏上轮回。

所以可以把白格分成两个集合 $A,B$，分别对应满足上述两种情况的白格。（怎么分先别管，后面会说）

对于 $A$ 集合点的期望步数，直接从终点跑 bfs 求出每个白点到终点的最小步数 $dis_{x,y}$ 即可。

对于 $B$ 集合，因为都是走回白格接着传送，所以每个点的期望步数都是相同的，记作 $E$。记每个白点可以走回自己的最小步数 $S_{x,y}$。当 $(x,y)$ 四联通的点中存在白点时 $S_{x,y}=1$，否则 $S_{x,y}=2$。

接下来为了方便计算 $E$，记白点数量为 $c$，$A$ 集合点数量为 $c_0$。

从 $B$ 集合白格传送也无非两种情况，传到 $A$ 集合的点，对 $E$ 贡献 $\frac{1}{c}\sum_{(x,y)\in A}dis_{x,y}$，或传回 $B$ 集合点，贡献 $\frac{(c-c_0)E+\sum_{(x,y)\in B}S_{x,y}}{c}$。所以：

$$E=\frac{1}{c}\sum_{(x,y)\in A}dis_{x,y}+\frac{(c-c_0)E+\sum_{(x,y)\in B}S_{x,y}}{c}$$

这么简单的方程自然难不倒聪明的魔法少女，直接解出：

$$E=\frac{1}{c_0}(\sum_{(x,y)\in A}dis_{x,y}+\sum_{(x,y)\in B}S_{x,y})$$

最终的答案就是 $\min\{step_1,pos+E\}$，做完了吗？但是偷懒的魔法少女希望最小化移动的期望次数。所以说你要找到一种划分 $A,B$ 集合的方式，使得 $E$ 尽量小。

竟然要划分集合，太头疼了啊。这个式子看着好像不好贪心或者 dp，我们先看看能不能在 $E$ 的表达式上动动手脚。

设所有白格构成的集合为 $W$，记 $tot=\sum_{(x,y)\in W}S_{x,y}$，这样 $E$ 可以写作：

$$E=\frac{1}{c_0}(tot+\sum_{(x,y)\in A}(dis_{x,y}-S_{x,y}))$$

这样就只和 $A$ 集合有关了。欸，这里我们注意到 $c_0$ 是 $\vert{}A\vert{}$，那我们是不是可以使用分数规划的思想来求出一个最小的 $E$ 的取值呢？

具体地，实数二分 $E$ 的值，考虑 check 怎么写，将上式等式的等号换成大于等于号，两边同时乘上 $c_0$，再把与 $E$ 相关的项移到右侧，放到求和里面，即：

$$tot+\sum_{(x,y)\in A}(dis_{x,y}-S_{x,y}-E)\le0$$

这里 $tot$ 是可以在二分前提前算的，后面那一项显然可以贪心做，把 $(x,y)\in W$ 里面 $(dis_{x,y}-S_{x,y}-E)\le0$ 满足的全部取上（相当于钦定其在 $A$ 集合）。贪完之后看最后的和是不是小于 $0$ 的即可。

因为要输出分数，顺手在二分 check 的时候算一下选到点的分子分母即可，于是我们就可以算出 $E_{\min}$ 了，好欸。

复杂度 $O(\log V(\sum n))$，瓶颈在于实数二分。

贴上~~丑陋~~优雅的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define double long double
int n,m;
int a[1005][1005];
int dis[1005][1005];
int S[1005][1005];
int dx[] = {0,1,0,-1};
int dy[] = {1,0,-1,0};
int tot;
int c0;
int val;
int istaskA,pos;
void bfs()
{
    for(int i = 1; i <= n; i++)
        for(int j = 1; j <= m; j++)
            dis[i][j] = -1;
    dis[n][m] = 0;
    queue<pair<int,int>> q;
    q.push({n,m});
    while(q.size())
    {
        int x = q.front().first,y = q.front().second;
        q.pop();
        if(!a[x][y]) continue;
        for(int i = 0; i < 4; i++)
        {
            int nx = x + dx[i],ny = y + dy[i];
            if(dis[nx][ny] != -1) continue;
            dis[nx][ny] = dis[x][y] + 1;
            q.push({nx,ny});
        }
    }
}
void print(int p,int q)
{
    int gcd = __gcd(p,q);
    p /= gcd,q /= gcd;
    cout << p << '/' << q << '\n';
}
bool check(double x)
{
    double cnt = tot;
    c0 = 0;
    val = tot;
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            if(!a[i][j] && dis[i][j] != -1 && dis[i][j] - S[i][j] - x <= 0)
            {
                c0++;
                cnt += dis[i][j] - S[i][j] - x;
                val += dis[i][j] - S[i][j];
            }
        }
    }
    return cnt <= 0;
}
void work()
{
    tot = 0,istaskA = 1,pos = 1e9;
    cin >> n >> m;
    for(int i = 1; i <= n; i++)
    {
        for(int j = 1; j <= m; j++)
        {
            char ch;
            cin >> ch;
            a[i][j] = (ch == 'C');
            istaskA &= a[i][j];
        }
    }
    if(istaskA)//上面说的分白格的想法需要原图至少有一个白点，模拟赛里这里的 A 性质是所有点都是黑点，所以得把这种情况特判掉
    {
        cout << n + m - 2 << "/1\n";
        return;
    }
    bfs();
    for(int i = 1; i <= n; i++)
        for(int j = 1; j <= m; j++)
        {
            if(!a[i][j])
            {
                pos = min(pos,i + j - 2);
                S[i][j] = 2;
                for(int k = 0; k < 4; k++)
                {
                    int nx = i + dx[k],ny = j + dy[k];
                    if(nx > 0 && ny > 0 && nx <= n && ny <= m && !a[nx][ny])
                    {
                        S[i][j]--;
                        break;
                    }
                }
                tot += S[i][j];
            }
        }
    double l = 0,r = 1e9;
    while(r - l > 1e-6)
    {
        double mid = (l + r) / 2;
        if(check(mid)) r = mid;
        else l = mid;
    }
    int ans = dis[1][1];
    if(ans == -1 || val + c0 * pos <= ans * c0) print(val + c0 * pos,c0);
    else print(ans,1);
}
main()
{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin >> t;
    while(t--) work();
}

```
