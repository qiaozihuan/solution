**前置芝士：AC 自动机、动态规划**

字典图上 DP 经典题。

首先将所有的字符串插入 AC 自动机，并求出自动机上的每一个点代表了几个字符串。

然后对于每一个点，不断跳失配指针，预处理出这个点的贡献，也就是这个点代表的字符串和它的后缀子串的数量。这样后面 DP 每次递推到这个点，要算多出现了几个组合技子串，只需要直接加上这个点的贡献就好了。

然后在字典图上进行 DP，令 $f_{i, j}$ 为走到字典图上 $i$ 号点，走了 $j$ 步的最大得分，假设点 $x$ 的贡献为 $val_x$，点 $i$ 的后继所构成的集合为 $C_i$，有转移：

$$
f_{x, j + 1} = \max_{x \in C_i}f_{i, j} + val_x
$$

时间复杂度 $O(k \sum |s_i|)$，其中 $|s_i|$ 表示字符串 $s_i$ 的长度。

# CODE

```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 320, kMaxN = 1e+3 + 3;
int n, k, tot, ans;
int ch[maxn][3], cnt[maxn], fail[maxn], val[maxn];
int f[maxn][kMaxN];//走到第i个点，走了j步最大得分
string s;
queue<int> q;
void insert()
{
    int cur = 0;
    for (char i : s)
    {
        int j = i - 'A';
        if (!ch[cur][j])
        {
            ch[cur][j] = ++tot;
        }
        cur = ch[cur][j];
    }
    cnt[cur]++;
}
void build()
{
    for (int i = 0; i < 3; i++)
    {
        if (ch[0][i])
        {
            q.push(ch[0][i]);
        }
    }
    while (!q.empty())
    {
        int now = q.front();
        q.pop();
        for (int i = 0; i < 3; i++)
        {
            int j = ch[now][i];
            if (j)
            {
                fail[j] = ch[fail[now]][i];
                q.push(j);
            }
            else
            {
                ch[now][i] = ch[fail[now]][i];
            }
        }
    }
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
    {
        cin >> s;
        insert();
    }
    build();
    for (int j = 0; j <= tot; j++)
    {
        for (int p = j; p; p = fail[p])
        {
            val[j] += cnt[p];
        }
    }
    memset(f, -0x3f, sizeof(f));
    f[0][0] = 0;
    for (int j = 0; j < k; j++)
    {
        for (int i = 0; i <= tot; i++)
        {
            for (int p = 0; p < 3; p++)
            {
                int o = ch[i][p];
                f[o][j + 1] = max(f[o][j + 1], f[i][j] + val[o]);
            }
        }
    }
    for (int i = 0; i <= tot; i++)
    {
        ans = max(ans, f[i][k]);
    }
    cout << ans;
    return 0;
}
```
