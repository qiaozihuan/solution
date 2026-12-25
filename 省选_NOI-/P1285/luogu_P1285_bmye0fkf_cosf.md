## [P1285](https://www.luogu.com.cn/problem/P1285)

首先先把图给反一下。那么，题目就转变为把所有点分成二分图，左右点数差最小是多少。

---

如果本身图（以下图均指反图）就不是二分图，那显然是不行的。

那么，对于图中的每一个连通块，显然它们分成二分图的左右点数差是一样的。也就是说，假设每一个连通块的差是 $a_1, \dots, a_m$，则相当于给每一个 $a_i$ 一个正负号 $s_i$，使得 $|\sum_{i=1}^ms_ia_i|$ 最小。

因为 $n$ 很小，直接 dp 即可。转移的时候记录一下符号，方便以后还原。

## 代码

```cpp
#include <iostream>
using namespace std;

#define MAXN 105
#define ZERO MAXN *MAXN

int n;

bool e[MAXN][MAXN];

int siz[MAXN];
int bsd[MAXN];
int cnt = 0;

int col[MAXN];
int blo[MAXN];

bool dfs(int p, int c, int s)
{
    col[p] = c;
    blo[p] = s;
    siz[s] += c;
    for (int i = 1; i <= n; i++)
    {
        if (e[p][i])
        {
            continue;
        }
        if (blo[i])
        {
            if (col[i] + c)
            {
                return true;
            }
        }
        else if (dfs(i, -c, s))
        {
            return true;
        }
    }
    return false;
}

bool re[ZERO << 1][MAXN];
int sd[ZERO << 1][MAXN];

void print(int t)
{
    int co = 0;
    for (int i = 1; i <= n; i++)
    {
        if (col[i] * bsd[blo[i]] == t)
        {
            co++;
        }
    }
    cout << co;
    for (int i = 1; i <= n; i++)
    {
        if (col[i] * bsd[blo[i]] == t)
        {
            cout << ' ' << i;
        }
    }
    cout << endl;
}

int main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
    {
        e[i][i] = true;
        int v;
        cin >> v;
        while (v)
        {
            e[i][v] = true;
            cin >> v;
        }
    }
    for (int i = 1; i < n; i++)
    {
        for (int j = i + 1; j <= n; j++)
        {
            e[i][j] = e[j][i] = e[i][j] && e[j][i];
        }
    }
    for (int i = 1; i <= n; i++)
    {
        if (!col[i])
        {
            if (dfs(i, 1, ++cnt))
            {
                cout << "No solution" << endl;
                return 0;
            }
        }
    }
    re[ZERO][0] = true;
    for (int i = 1; i <= cnt; i++)
    {
        for (int j = 0; j < ZERO << 1; j++)
        {
            if (re[j][i - 1])
            {
                if (!re[j + siz[i]][i])
                {
                    re[j + siz[i]][i] = true;
                    sd[j + siz[i]][i] = 1;
                }
                if (!re[j - siz[i]][i])
                {
                    re[j - siz[i]][i] = true;
                    sd[j - siz[i]][i] = -1;
                }
            }
        }
    }
    int rab = 0;
    for (int j = 0; j < ZERO; j++)
    {
        if (re[j + ZERO][cnt])
        {
            rab = j + ZERO;
            break;
        }
        if (re[ZERO - j][cnt])
        {
            rab = ZERO - j;
            break;
        }
    }
    for (int i = cnt; i; i--)
    {
        bsd[i] = sd[rab][i];
        rab -= sd[rab][i] * siz[i];
    }
    print(1);
    print(-1);
    return 0;
}

```
