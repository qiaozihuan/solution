# [P12260 の题解](https://www.luogu.com.cn/problem/P12260)

~~在大佬 @[$\text{\color{red}Y\color{black}ANJINe}$](https://www.luogu.com.cn/user/1035730) 的嘲讽下，我打了 2 个多小时才打出来。~~

~~写法过烂，复杂度 $O(2^N5^NN^4)=O(10^NN^4)$，同样的代码交了 $3$ 次才过。~~

![评测姬还是太强了](https://cdn.luogu.com.cn/upload/image_hosting/xx61z8r7.png)

## 正文

考虑状压递推（简单易想）。

我们考虑要如何描述一行的状态。

注意到要处理的是连通块，而 $N\leq 8$，故一行最多只有 $4$ 个连通块。

所以我们用 $5$ 进制的一个数去描述这一行长什么样，$0$ 表示不放，$1,2,3,4$ 表示分别处于哪个连通块。

> 注：其实一行内不会有 $4$ 个连通块，这样至少要建造 $10$ 个点才能连成两个连通块，而 $K\leq 8$，所以一行内最多只会有 $3$ 个连通块。

这样一来，就很好实现了。

## 实现

我们需要实现一个最重要的函数 `getstate`。

就是给定上一行长啥样（$5$ 进制），这一行哪些位置建造（$2$ 进制），返回这一行长啥样（$5$ 进制）和共几个连通块。

```cpp
//                   上一行长啥样, 当前放啥,本来几个块
// 返回 长啥样,几个块
pair<int, int> getstate(int lst, int cur, int sum)
```

我们用并查集维护每个点处于哪个连通块，并用一个数组 `cnt` 记录出现过的连通块的数量。

如果上一行有**连通块被这一行连在一起了**，一定要统计好连通块数量。也正因如此，每一行可能**不止两个**连通块（**最大的坑**）（其实 @[$\text{\color{red}Y\color{black}ANJINe}$](https://www.luogu.com.cn/user/1035730) 告诉我了，我没踩）。

接下来考虑怎么设状态，我用了一个奇丑无比的 `map` 来存。

```cpp
map<it3, int> f[N];
//  f[行][长啥样,放了几个了,共几个连通块] = 方案数
```

这样我们直接调用 `getstate` 预处理第一行的情况，然后按行递推。

每次递推枚举这一行的长啥样（$5$ 进制）和下一行哪些建造（$2$ 进制），然后用 `getstate` 得到下一行的长啥样（$5$ 进制）和共几个连通块，然后累加进下一行即可。

大致长这样：

```cpp
for (int i = 1; i < n; ++i)
    for (auto [key, val] : f[i])
        auto [s, used, old] = key;
        for (int t = 0; t < (1 << n); ++t)
            if (check(i + 1, t))
                auto [tt, sum] = getstate(s, t, old);
                if (popcnt[t] + used <= k)
                    f[i + 1][it3{tt, popcnt[t] + used, sum}] += val;
```

至于 `check` 就是直接判断建造的地方是否和障碍物重叠。

### 优化

`getstate` 我写的是 $O(N^3)$ 的，所以加了个记忆化。

至于复杂度就是枚举行乘上枚举长啥样（$5$ 进制）乘上枚举下一行建造（$2$ 进制）乘上 `getstate` 的复杂度，也就是 $O(N\times 5^N\times 2^N\times N^3)=O(10^NN^4)$。

因为用了 `map` 存状态，不用跑满 $O(5^N)$，所以还是 $3s$ 内其实刚好跑的过的。

#### 额外的优化

其实 $2^N$ 可以预处理，也跑不满，但我太懒了，主要还是记忆化。

`map` 存状态，其实可以用 `vector/hashmap` 存状态，但我懒得改了。

## code

我的代码保留了调试输出，有兴趣可以看一看到底是怎么实现的。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int N = 9;
const int W = 5;

int n;

template <typename T, size_t N>
std::ostream &operator<<(std::ostream &os, const std::array<T, N> &arr)
{
    os << "{ ";
    for (int i = 0; i < n; ++i)
    {
        os << arr[i] << ", "[i == n - 1];
    }
    os << "}";
    return os;
}

#ifndef ONLINE_JUDGE
template <typename T>
inline void _debug(const T &t) { cerr << t << '\n'; }
template <typename T, typename... Args>
inline void _debug(const T &t, const Args &...rest)
{
    cerr << t << ' ';
    _debug(rest...);
}
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif

using it3 = array<int, 3>;

constexpr auto get_power()
{
    array<int, N> res = {1};
    for (int i = 1; i < N; ++i)
    {
        res[i] = res[i - 1] * W;
    }
    return res;
}
constexpr auto pw = get_power();
#define get(x, i) (((x) / pw[i]) % W)

constexpr auto get_popcnt()
{
    array<int, 1 << N> res = {0};
    for (int i = 1; i < (1 << N); ++i)
    {
        res[i] = res[i ^ (i & -i)] + 1;
    }
    return res;
}
constexpr auto popcnt = get_popcnt();

array<int, N> div(int x) // 分解 5 进制
{
    array<int, N> res;
    for (int i = 0; i < N; ++i)
    {
        res[i] = get(x, i);
    }
    return res;
}

// 长啥样 5 进制
// 放啥 2 进制

int k;
int a[N];
map<it3, int> f[N];
//  f[行][长啥样,放了几个了,共几个连通块] = 方案数

// 判断能否放  第几行, 放啥
int check(int i, int cur)
{
    return (a[i] & cur) == 0;
}

int fat[N + N];
int getfat(int x)
{
    return x == fat[x] ? x : (fat[x] = getfat(fat[x]));
}

struct Hash
{
    size_t operator()(pair<int, int> const &x) const
    {
        return (x.first << (N + N)) + x.second;
    }
};

unordered_map<pair<int, int>, pair<int, int>, Hash()> ok;

//                   上一行长啥样, 当前放啥,本来几个块
// 返回 长啥样,几个块
pair<int, int> getstate(int lst, int cur, int sum)
{
    if (cur == 0)
    {
        return {0, sum};
    }
    if (ok.count({lst, cur}))
    {
        auto ggg = ok[{lst, cur}];
        ggg.second += sum;
        return ggg;
    }
    int _l = lst, _c = cur, _s = sum;
    int res = 0, cnt[W];
    memset(cnt, 0, sizeof cnt);
    for (int i = 1; i < N + N; ++i)
    {
        fat[i] = i;
    }
    for (int i = 1; i <= n; ++i)
    {
        if ((cur >> (i - 1)) & 1)
        {
            if (get(lst, i - 1))
            {
                fat[getfat(i)] = getfat(i + N); // +N 表示上一行
            }
            if (i > 1 && (cur >> (i - 2)) & 1)
            {
                fat[getfat(i)] = getfat(i - 1);
            }
        }
    }
    for (int i = 1; i < N + N; ++i)
    {
        getfat(i);
    }
    for (int i = 1; i <= n; ++i)
    {
        for (int j = 1; j <= n; ++j)
        {
            if (fat[i + N] == fat[j] && ((cur >> (j - 1)) & 1))
            {
                res += pw[j - 1] * get(lst, i - 1);
                cnt[get(lst, i - 1)] = 1;
                cur ^= (1 << (j - 1));
            }
        }
    }
    int lllst = lst;
    for (int i = 1; i <= n; ++i)
    {
        for (int j = i + 1; j <= n; ++j)
        {
            if (fat[i + N] == fat[j + N] && get(lllst, i - 1) != get(lllst, j - 1))
            {
                --sum;
                for (int o = j; o <= n; ++o)
                {
                    if (fat[o + N] == fat[i + N])
                    {
                        fat[o + N] = 0;
                    }
                }
            }
        }
    }
    for (int i = 1, ccnt = 1; i <= n; ++i)
    {
        if ((cur >> (i - 1)) & 1)
        {
            while (cnt[ccnt])
            {
                ++ccnt;
            }
            cnt[ccnt] = 1;
            ++sum;
            for (int j = 1; j <= n; ++j)
            {
                if (fat[j] == fat[i])
                {
                    res += pw[j - 1] * ccnt;
                    cur ^= (1 << (j - 1));
                }
            }
        }
    }
    ok[{_l, _c}] = {res, _s - sum};
    return {res, sum};
}

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    cin >> n >> k;
    for (int i = 1; i <= n; ++i)
    {
        for (int j = 1; j <= n; ++j)
        {
            char ch;
            cin >> ch;
            a[i] |= (ch == '#') << (j - 1);
        }
    }
    for (int s = 0; s < (1 << n); ++s) // 预处理第 1 行
    {
        if (check(1, s))
        {
            auto [ss, sum] = getstate(0, s, 0);
            debug(div(ss), popcnt[s], sum);
            f[1][it3{ss, popcnt[s], sum}] = 1;
        }
    }
    for (int i = 1; i < n; ++i)
    {
        debug(i, "---------------------------");
        for (auto [key, val] : f[i])
        {
            auto [s, used, old] = key;
            if (s == 0 && old > 2)
            {
                continue;
            }
            debug(i, div(s));
            debug(used, old, val);
            for (int t = 0; t < (1 << n); ++t)
            {
                if (check(i + 1, t))
                {
                    auto [tt, sum] = getstate(s, t, old);
                    debug(div(s), used, old);
                    debug(div(tt), sum, " ");
                    if (popcnt[t] + used <= k)
                    {
                        f[i + 1][it3{tt, popcnt[t] + used, sum}] += val;
                    }
                }
            }
        }
    }
    int ans = 0;
    for (auto [key, val] : f[n])
    {
        auto [s, used, sum] = key;
        debug(div(s), used, val, sum);
        if (sum == 2 && used == k)
        {
            ans += val;
        }
    }
    cout << ans << '\n';

    return 0;
}
```
