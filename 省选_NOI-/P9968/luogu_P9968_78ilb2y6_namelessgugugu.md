#### 题意

给定长度为 $n$ 的 01 字符串 $s$，进行 $n$ 次操作：

第 $i$ 次操作中，将 $i$ 的二进制表示写成无前导零的 01 字符串 $t_i$（高位在前），找到 $t_i$ 在当前的 $s$ 中所有作为子串出现的位置，选择最靠前的一个删掉，如果找不到这样的子串，则什么都不做。

对于每次操作，求出删去的 $t_i$ 的位置（若没有成功删去则输出 $-1$）以及操作前 $s$ 有几个子串等于 $t_i$。

$1 \leq n \leq 10^6$。

#### 题解

由于 $|t_i| \leq \log n$，只需要维护串的长度不超过 $\log n$ 的 $O(n \log n)$ 个子串，每次删除操作会分别增删 $O(\log^2 n)$ 个子串。

又注意到 $\sum\limits_{i=1}^k \log i = O(k \log k)$，故若进行了 $k$ 次删除操作，则 $k = O(\frac{n}{\log n})$，所以总共的子串变化数应该为 $O(n \log n)$。

如果暴力用数据结构维护这 $O(n \log n)$ 次子串的变化可以做到 $O(n \log^2 n)$，如果用的是比较快的数据结构已经可以通过，但实际上还可以更快。

注意到要求的只有对于每个 $t_i$ 求出其第一次出现的位置和出现次数。后者是好求的，只要开个变量记录数量即可，而前者的问题在于，即使现在出现了一个靠前的 $t_i$，也可能在之后被删掉，所以不太好直接维护最小值。

考虑用 `vector` 按时间顺序存下某个 $t_i$ 的每次出现 / 消失的位置，然后倒序遍历该 `vector`，记录一个桶 $b_j$ 表示在当前考虑的这段后缀中，以第 $j$ 个位置为开头的 $t_i$ 串被删去了几次，遍历到一次消失事件则令对应的 $b_j \gets b_j + 1$，出现事件则令 $b_j \gets b_j - 1$，如果某次操作后 $b_j < 0$，则说明 $j$ 这个位置上的 $t_i$ 串直到最后都没有被删除，于是可以将所有这样的 $j$ 取 $\min$ 得到 $t_i$ 第一次出现的位置。

注意清空桶的时候需要再遍历一遍 `vector` 而不是直接 `memset`。

这样做的复杂度为 $O(n \log n)$，去掉了数据结构带的 $\log$。

#### 代码

与上文表述有点不同的是代码里我把操作按 $|t_i|$ 分类，每次重构一下，不影响复杂度，`buc[j]` 实际上是 $-b_j$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <utility>
#include <vector>
#include <array>
#define FILEIO(filename) (freopen(filename ".in", "r", stdin), freopen(filename ".out", "w", stdout))
typedef long long ll;
typedef unsigned long long ull;
using std::pair, std::vector, std::array;
const int N = (1 << 20) + 5;
int n;
char s[N];
int pre[N], nxt[N];
struct BiT
{
    int t[N];
    inline void update(int x, int v)
    {
        for (; x <= n;x += x & -x)
            t[x] += v;
        return;
    }
    inline int query(int x)
    {
        int res = 0;
        for (; x;x &= x - 1)
            res += t[x];
        return res;
    }
} Id;
vector<int> vec[N];
int rfir[N], rcnt[N];
int buc[N];
void erase(int x)
{
    pre[nxt[x]] = pre[x];
    nxt[pre[x]] = nxt[x];
    Id.update(x, -1);
    return;
}
void update(vector<int> self, vector<int> el, vector<int> er)
{
    int k = self.size() - 1;
    vector<int> pv[2], sv[2];
    sv[0].resize(el.size() + 1);
    for (int i = 0; i < (int)el.size();++i)
        sv[0][i + 1] = sv[0][i] | ((s[el[el.size() - i - 1]] - '0') << i);
    sv[1].resize(self.size() + 1);
    for (int i = 0; i < (int)self.size();++i)
        sv[1][i + 1] = sv[1][i] | ((s[self[self.size() - i - 1]] - '0') << i);
    pv[0].resize(self.size() + 1);
    for (int i = 0; i < (int)self.size();++i)
        pv[0][i + 1] = (pv[0][i] << 1) | (s[self[i]] - '0');
    pv[1].resize(er.size() + 1);
    for (int i = 0; i < (int)er.size();++i)
        pv[1][i + 1] = (pv[1][i] << 1) | (s[er[i]] - '0');
    for (int i = 1; i <= k;++i)
        if((int)el.size() >= i)
        {
            int v = (sv[0][i] << (k - i + 1)) | pv[0][k - i + 1];
            if(v >= (1 << k) && v <= n)
                vec[v].push_back(-el[el.size() - i]);
        }
    for (int i = 1; i <= k;++i)
        if((int)er.size() >= k - i + 1)
        {
            int v = (sv[1][i] << (k - i + 1)) | pv[1][k - i + 1];
            if(v >= (1 << k) && v <= n)
                vec[v].push_back(-self[self.size() - i]);
        }
    for (int i = 1; i <= k;++i)
        if((int)el.size() >= i && (int)er.size() >= k - i + 1)
        {
            int v = (sv[0][i] << (k - i + 1)) | pv[1][k - i + 1];
            if(v >= (1 << k) && v <= n)
                vec[v].push_back(el[el.size() - i]);
        }
    return;
}
void solve(void)
{
    memset(rfir, 0xff, sizeof(rfir));
    for (int i = 1; i <= n; ++i)
        Id.update(i, 1);
    nxt[0] = 1, pre[n + 1] = n;
    for (int i = 1; i <= n; ++i)
        pre[i] = i - 1, nxt[i] = i + 1;
    for (int k = 0; n >> k; ++k)
    {
        int len = Id.query(n);
        if(len <= k)
            return;
        int now = 0;
        int pt = 0;
        for (int i = 0; i < k; ++i)
            pt = nxt[pt], now = (now << 1) | (s[pt] - '0');
        for (int i = nxt[0];; i = nxt[i])
        {
            pt = nxt[pt];
            if (pt == n + 1)
                break;
            now = ((now << 1) | (s[pt] - '0')) & ((1 << (k + 1)) - 1);
            if (now >= (1 << k) && now <= n)
                vec[now].push_back(i);
        }
        for (int i = (1 << k); i <= std::min(n, (1 << (k + 1)) - 1); ++i)
        {
            std::reverse(vec[i].begin(), vec[i].end());
            int mn = n + 1, cnt = 0;
            for (int x : vec[i])
                if (x < 0)
                    --buc[-x], --cnt;
                else
                {
                    ++buc[x], ++cnt;
                    if (buc[x] > 0)
                        mn = std::min(mn, x);
                }
            for (int x : vec[i])
                if (x < 0)
                    ++buc[-x];
                else
                    --buc[x];
            if (mn == n + 1)
                continue;
            rfir[i] = Id.query(mn), rcnt[i] = cnt;
            vector<int> self, ext[2];
            self.reserve(k + 1);
            ext[0].reserve(k);
            ext[1].reserve(k);
            int mx = mn;
            self.push_back(mn);
            for (int j = 0; j < k; ++j)
                mx = nxt[mx], self.push_back(mx);
            for (int j = pre[mn]; (int)ext[0].size() < k && j != 0;j = pre[j])
                ext[0].push_back(j);
            std::reverse(ext[0].begin(), ext[0].end());
            for (int j = nxt[mx]; (int)ext[1].size() < k && j != n + 1;j = nxt[j])
                ext[1].push_back(j);
            update(self, ext[0], ext[1]);
            for(int x : self)
                erase(x);
        }
    }
    return;
}
int main(void)
{
    scanf("%d%s", &n, s + 1);
    solve();
    for (int i = 1; i <= n;++i)
        printf("%d %d\n", rfir[i], rcnt[i]);
    return 0;
}
```
