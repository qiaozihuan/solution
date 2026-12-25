我们依次枚举 $c$ 的所有二进制位，设当前枚举到第 $i$ 位。将第 $i$ 位是 $0$ 的所有操作一并处理，求出每个位置 $k$ 的和，记为 $a_{i,j}$。同理，将第 $i$ 位是 $1$ 的所有操作一并处理，求出每个位置 $k$ 的和，记为 $b_{i,j}$。这很容易通过二维差分求解。对于一个位置 $(x,y)$，如果 $a_{x,y} \gt b_{x,y}$ 那若有解第 $i$ 位一定为 $0$，反之如果 $a_{x,y} \lt b_{x,y}$ 那若有解第 $i$ 位一定为 $1$，如果相等直接判无解。将所有二进制位拼起来我们就能得到这一位可能的答案，如果有解答案一定是它。

  接下来我们需要判断每一位是否有解。先二维差分预处理每个位置所有操作 $k$ 的和，记为 $s_{x,y}$。然后对于每一个 $c$，我们使用二维差分加二维树状数组维护每一个位置所有 $c$ 操作 $k$ 的和，若当前位置和 $\gt \frac{1}{2}s_{x,y}$ 就有解，否则无解。

代码示例：
```cpp
#include <iostream>
#include <cstring>
#include <vector>

using namespace std;

using ll = long long;
constexpr int maxn = 1000, maxm = 500000, maxk = 19;
ll a[maxn + 5][maxn + 5], b[maxn + 5][maxn + 5];
int ans[maxn + 5][maxn + 5];
int n, m;

struct s_t
{ int x1, y1, x2, y2, k; };
vector<s_t> vec[maxm + 5];

struct p_t
{ int x, y; };
vector<p_t> p[maxm + 5];

inline int lowbit(int x)
{ return x & -x; }

void add(int x, int y, int v)
{
    for (int i = x; i <= n; i += lowbit(i))
        for (int j = y; j <= n; j += lowbit(j))
            a[i][j] += v;
}

ll query(int x, int y)
{
    ll ans = 0;
    for (int i = x; i; i -= lowbit(i))
        for (int j = y; j; j -= lowbit(j))
            ans += a[i][j];
    return ans;
}

int main()
{
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);

    cin >> n >> m;
    for (int i = 1; i <= m; i++)
    {
        int x1, y1, x2, y2, c, k;
        cin >> x1 >> y1 >> x2 >> y2 >> c >> k;
        vec[c].push_back({x1, y1, x2, y2, k});
    }

    for (int bit = 0; bit <= maxk; bit++)
    {
        memset(a, 0, sizeof(a));
        memset(b, 0, sizeof(b));

        for (int c = 1; c <= m; c++)
            for (auto [x1, y1, x2, y2, k] : vec[c])
                if (0 == (c >> bit & 1))
                {
                    a[x1][y1] += k; a[x2 + 1][y2 + 1] += k;
                    a[x1][y2 + 1] -= k; a[x2 + 1][y1] -= k;
                }
                else
                {
                    b[x1][y1] += k; b[x2 + 1][y2 + 1] += k;
                    b[x1][y2 + 1] -= k; b[x2 + 1][y1] -= k;
                }

        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= n; j++)
            {
                a[i][j] += a[i - 1][j] + a[i][j - 1] - a[i - 1][j - 1];
                b[i][j] += b[i - 1][j] + b[i][j - 1] - b[i - 1][j - 1];

                if (b[i][j] > a[i][j])
                    ans[i][j] |= 1 << bit;
            }
    }

    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            if (ans[i][j] > 0 && ans[i][j] <= m)
                p[ans[i][j]].push_back({i, j});
            else
                ans[i][j] = -1;

    memset(a, 0, sizeof(a));
    memset(b, 0, sizeof(b));

    for (int c = 1; c <= m; c++)
        for (auto [x1, y1, x2, y2, k] : vec[c])
        {
            b[x1][y1] += k; b[x2 + 1][y2 + 1] += k;
            b[x1][y2 + 1] -= k; b[x2 + 1][y1] -= k;
        }
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            b[i][j] += b[i][j - 1] + b[i - 1][j] - b[i - 1][j - 1];

    for (int c = 1; c <= m; c++)
    {
        for (auto [x1, y1, x2, y2, k] : vec[c])
        {
            add(x1, y1, k);
            add(x2 + 1, y2 + 1, k);
            add(x1, y2 + 1, -k);
            add(x2 + 1, y1, -k);
        }
        
        for (auto [x, y] : p[c])
            if (query(x, y) << 1 <= b[x][y])
                ans[x][y] = -1;
        
        for (auto [x1, y1, x2, y2, k] : vec[c])
        {
            add(x1, y1, -k);
            add(x2 + 1, y2 + 1, -k);
            add(x1, y2 + 1, k);
            add(x2 + 1, y1, k);
        }
    }

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
            cout << ans[i][j] << " ";
        cout << endl;
    }

    return 0;
}
```
