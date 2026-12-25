这个题面……

虽然我一眼就看出来题目在说啥，但很难把这个东西解释清楚。三个条件整合一下，其实就是，最里面有个同色连通块，然后有一个异色连通块将其完全包含，然后再有另一个异色连通块将上一个连通块完全包含，等等，直到边框。例如下图就是一个符合条件的图。

![](https://cdn.luogu.com.cn/upload/image_hosting/z5ij8om0.png)

因为操作可逆，所以我们考虑找到一个中间态，把两个图像都转化成中间态，然后合并一下就可以了。可以考虑如下操作：

![](https://cdn.luogu.com.cn/upload/image_hosting/yuvsdk8t.png)

即不断把内层填满外层。

显然不能随便选一个点将其翻转颜色，因为我们不能破坏原图的性质。

这里有两种错误的做法：

> 每次选择一个与内层相邻的外层点，将其翻转，直到填满。

> 将所有外层的点按照其到外层边界的距离排序，先替换距离大的。

这两个都是错的，因为能给出反例。

![](https://cdn.luogu.com.cn/upload/image_hosting/b39roh70.png)

事实上，我们综合一下就能得到正确答案。我们每次选择与内层相邻的点中，与外层边界距离最大的点。

例如，在上图中，我们不会选择中间两个距离为 $6$ 的点，因为它不与内层相邻。我们也不会选择右上角的那个 $1$，因为旁边有距离更大的点。

感性理解一下发现挺对的。

至于题目中要求的 $2.5 \times 10^5$ 步的限制，个人认为没用。

顺带说一下，题面里貌似没说给定的两个图一定合法，但数据中貌似保证了。

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

#define MAXN 120

using pii = pair<int, int>;

int n, m;

char ch[MAXN][MAXN], leftop = 0;
bool flg = false;
int ly = 0;

int dis[MAXN][MAXN];

int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};

vector<pii> calc()
{
    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < m; j++)
        {
            cin >> ch[i][j];
        }
    }
    if (!leftop) // 判断最外层是否相等。最外层的颜色无法改变
    {
        leftop = ch[0][0];
    }
    else if (leftop != ch[0][0])
    {
        flg = true;
        return {};
    }
    vector<pii> res;
    for (int l = 1; true; l++)
    {
        int L = l - 1, R = m - l, U = l - 1, D = n - l;
        char cur = ch[U][L];
        for (int i = U; i <= D; i++)
        {
            for (int j = L; j <= R; j++)
            {
                dis[i][j] = n * m;
            }
        }
        queue<pii> q;
        priority_queue<pair<int, pii>> pq;
        for (int i = U; i <= D; i++)
        {
            q.emplace(i, L);
            if (L != R)
            {
                q.emplace(i, R);
            }
            dis[i][L] = dis[i][R] = 0;
        }
        for (int j = L + 1; j < R; j++)
        {
            q.emplace(U, j);
            if (U != D)
            {
                q.emplace(D, j);
            }
            dis[U][j] = dis[D][j] = 0;
        }
        int c = 0;
        while (!q.empty())
        {
            auto [u, v] = q.front();
            q.pop();
            bool inq = false;
            for (int i = 0; i < 4; i++)
            {
                int x = u + dx[i], y = v + dy[i];
                if (x < U || x > D || y < L || y > R || dis[x][y] != n * m)
                {
                    continue;
                }
                if (ch[u][v] != ch[x][y])
                {
                    if (!inq && u != U && u != D && v != L && v != R)
                    {
                        pq.emplace(dis[u][v], pii{u, v});
                        inq = true;
                    }
                    continue;
                }
                dis[x][y] = dis[u][v] + 1;
                q.emplace(x, y);
                c++;
            }
        }
        if (c == (R - L - 1) * (D - U - 1) || L == R || U == D) // 最内层
        {
            if (!ly)
            {
                ly = l;
            }
            else if (ly != l) // 层数也要相等
            {
                flg = true;
            }
            return res;
        }
        else
        {
            while (!pq.empty())
            {
                auto [u, v] = pq.top().second;
                pq.pop();
                if (ch[u][v] != cur)
                {
                    continue;
                }
                res.emplace_back(u, v);
                for (int i = 0; i < 4; i++)
                {
                    int x = u + dx[i], y = v + dy[i];
                    if (x <= U || x >= D || y <= L || y >= R || ch[x][y] != cur)
                    {
                        continue;
                    }
                    pq.emplace(dis[x][y], pii{x, y});
                }
                if (ch[u][v] == '.')
                {
                    ch[u][v] = '#';
                }
                else
                {
                    ch[u][v] = '.';
                }
            }
        }
    }
}

int main()
{
    cin >> m >> n; // 注意输入和输出要先列后行
    vector<pii> a = calc(), b = calc();
    if (flg)
    {
        cout << "IMPOSSIBLE\n";
        return 0;
    }
    for (auto [x, y] : a)
    {
        cout << y << ' ' << x << '\n';
    }
    reverse(b.begin(), b.end());
    for (auto [x, y] : b)
    {
        cout << y << ' ' << x << '\n';
    }
    return 0;
}

```
