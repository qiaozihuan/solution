每个点问一次 $d=1$，然后问一次 $d=h+1$，这样可以得到根以及第二层的和。同时目前已知和全局除了最底下一层和前两层若干倍系数的和。

取出两个第二层的点问一次 $d=h$，再把这两个点单独扣掉即可。

然后这题竟然还有[加强版](https://uoj.ac/contest/103/problem/1014)，需要大粪逃。

提一嘴加强版（我只会 $59.2$），就是暴力手模 $h\in[2,8]$，举个 $h=5$ 的例子。

1. 先花 $n-1$ 次询问问出第一层和第二层的集合；
2. 再问两次找到根；
3. 用根求出第二层和第三层的和；
4. 再给第二层的两点各问一遍 $d=1,4,5$，分别得到第三层和两倍第一层，第四层，第五层的和；
5. 咔咔咔加起来去重就行，一查发现刚好压线。

第四步可以看图：

![极有可能炸](https://page.xo.je/aaronpic/d86ddb0e-f0ab-4678-8f19-6aad2d6332b9.png)

这里就给出加强版的 $59.2$ 分代码，欢迎借鉴。

据说正解是一般化这个过程，可以观摩代码中不同树高的手模实现来理解。

```cpp
#ifndef TREE_H
#define TREE_H

long long solve(int subtask, int h);

long long ask(int u, int d);

#endif // TREE_H

#include <bits/stdc++.h>
using namespace std;
using ll = long long;
namespace
{
#ifndef ONLINE_JUDGE
    template <typename T>
    void _debug(const T &t) { cerr << t << '\n'; }
    template <typename T, typename... Args>
    void _debug(const T &t, const Args &...rest)
    {
        cerr << t << ' ';
        _debug(rest...);
    }
#define debug(...) _debug(#__VA_ARGS__ " =", __VA_ARGS__)
#else
#define debug(...) 0
#endif
    template <typename Iterator>
    struct _Range
    {
        Iterator l, r;
        friend ostream &operator<<(ostream &os, const _Range &t)
        {
            if (t.l >= t.r)
            {
                return os << "[]";
            }
            os << '[' << *t.l;
            for (auto i = next(t.l); i != t.r; ++i)
            {
                os << ',' << *i;
            }
            return os << ']';
        }
    };
    template <typename Container>
    auto Range(const Container &c) -> _Range<decltype(begin(c))> { return {begin(c), end(c)}; }
    template <typename T, size_t N>
    auto Range(const T (&arr)[N]) -> _Range<const T *> { return {arr, arr + N}; }
    template <typename Container>
    auto Range(const Container &c, size_t l, size_t r) -> _Range<decltype(begin(c))>
    {
        auto start = begin(c) + min(l, c.size());
        auto end = begin(c) + min(r, c.size());
        return {start, end};
    }
    template <typename T, size_t N>
    auto Range(const T (&arr)[N], size_t l, size_t r) -> _Range<const T *> { return {arr + min(l, N), arr + min(r, N)}; }
    template <typename T1, typename T2>
    ostream &operator<<(ostream &os, const pair<T1, T2> &p) { return os << '(' << p.first << ',' << p.second << ')'; }
#define D debug
#define Rg Range
#define ifD(cond, ...)      \
    if (cond)               \
    {                       \
        debug(__VA_ARGS__); \
    }
} // namespace debug

#define OFFLINE_JUDGE

#ifdef OFFLINE_JUDGE
constexpr int CANDEBUG = 0;
#else
constexpr int CANDEBUG = 1;
#endif

map<array<int, 2>, ll> mp;
ll query(int u, int d)
{
    if (mp.count({u, d}) == 0)
    {
        mp[{u, d}] = ask(u, d);
    }
    ifD(CANDEBUG, u, d, mp[{u, d}]);
    return mp[{u, d}];
}
namespace h2
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        for (int i = 1; i <= n; ++i)
        {
            if (query(i, 2) == 0)
            {
                return query(i, 1) + query(1 + (i == 1), 1);
            }
        }
        return -1;
    }
} // namespace h2

namespace h3
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        ll d4[8]{}, d2cnt = 0;
        for (int i = 1; i < n; ++i)
        {
            d4[i] = query(i, 4);
            d2cnt += !!d4[i];
        }
        if (d2cnt == 3)
        {
            map<ll, int> mp2;
            for (int i = 1; i <= n; ++i)
            {
                if (d4[i])
                {
                    ++mp2[d4[i]];
                }
            }
            for (auto [key, cnt] : mp2)
            {
                if (cnt == 3)
                {
                    d4[n] = key;
                }
                if (cnt == 1)
                {
                    d4[n] = key;
                }
            }
        }
        vector<int> a12;
        ll sum3 = 0, d3[3]{};
        for (int i = 1; i <= n; ++i)
        {
            if (!d4[i])
            {
                a12.push_back(i);
            }
            sum3 += d4[i];
        }
        sum3 /= 2;
        int rt = 0;
        d3[0] = query(a12[0], 3);
        d3[1] = query(a12[1], 3);
        if (!d3[0])
        {
            rt = a12[0];
        }
        else if (!d3[1])
        {
            rt = a12[1];
        }
        else
        {
            rt = a12[2];
        }
        ll sum2 = query(rt, 1), sum1 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3;
    }
} // namespace h3

namespace h4
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        vector<int> a12;
        for (int i = 1; i < n; ++i)
        {
            if (!query(i, 5))
            {
                a12.push_back(i);
            }
        }
        if (a12.size() < 3ULL)
        {
            a12.push_back(n);
        }
        int rt = a12[2];
        if (!query(a12[0], 4))
        {
            rt = a12[0];
        }
        else if (!query(a12[1], 4))
        {
            rt = a12[1];
        }
        ll sum2 = query(rt, 1);
        ll sum3 = query(rt, 2);
        ll sum4 = query(rt, 3);
        ll sum1 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3 + sum4;
    }
} // namespace h4

namespace h5
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        vector<int> a12;
        for (int i = 1; i < n; ++i)
        {
            if (!query(i, h + 1))
            {
                a12.push_back(i);
            }
        }
        if (a12.size() < 3ULL)
        {
            a12.push_back(n);
        }
        int rt = a12[2];
        if (!query(a12[0], h))
        {
            rt = a12[0];
        }
        else if (!query(a12[1], h))
        {
            rt = a12[1];
        }
        ll sum2 = query(rt, 1), sum3 = query(rt, 2);
        ll sum1 = 0, sum4 = 0, sum5 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
                sum4 += query(i, 4);
                sum5 += query(i, 5);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3 + sum4 + sum5;
    }
} // namespace h5

namespace h6
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        vector<int> a12;
        for (int i = 1; i < n; ++i)
        {
            if (!query(i, h + 1))
            {
                a12.push_back(i);
            }
        }
        if (a12.size() < 3ULL)
        {
            a12.push_back(n);
        }
        int rt = a12[2];
        if (!query(a12[0], h))
        {
            rt = a12[0];
        }
        else if (!query(a12[1], h))
        {
            rt = a12[1];
        }
        ll sum2 = query(rt, 1), sum3 = query(rt, 2);
        ll sum1 = 0, sum46 = 0, sum5 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
                sum5 += query(i, 5);
                sum46 += query(i, 4);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3 + sum46 + sum5;
    }
} // namespace h6

namespace h7
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        vector<int> a12;
        for (int i = 1; i < n; ++i)
        {
            if (!query(i, h + 1))
            {
                a12.push_back(i);
            }
        }
        if (a12.size() < 3ULL)
        {
            a12.push_back(n);
        }
        int rt = a12[2];
        if (!query(a12[0], h))
        {
            rt = a12[0];
        }
        else if (!query(a12[1], h))
        {
            rt = a12[1];
        }
        ll sum2 = query(rt, 1), sum3 = query(rt, 2);
        ll sum1 = 0, sum46 = 0, sum57 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
                sum57 += query(i, 5);
                sum46 += query(i, 4);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3 + sum46 + sum57;
    }
} // namespace h7

namespace h8
{
    long long solve(int h)
    {
        int n = (1 << h) - 1;
        vector<int> a12;
        for (int i = 1; i < n; ++i)
        {
            if (!query(i, h + 1))
            {
                a12.push_back(i);
            }
        }
        if (a12.size() < 3ULL)
        {
            a12.push_back(n);
        }
        int rt = a12[2];
        if (!query(a12[0], h))
        {
            rt = a12[0];
        }
        else if (!query(a12[1], h))
        {
            rt = a12[1];
        }
        ll sum2 = query(rt, 1), sum3 = query(rt, 2), sum4 = query(rt, 3);
        ll sum1 = 0, sum68 = 0, sum57 = 0;
        for (int i : a12)
        {
            if (i != rt)
            {
                sum1 += query(i, 1);
                sum57 += query(i, 5);
                sum68 += query(i, 6);
            }
        }
        sum1 = (sum1 - sum3) / 2;
        return sum1 + sum2 + sum3 + sum4 + sum68 + sum57;
    }
} // namespace h8

namespace hother
{
    ll solve(int h)
    {
        int n = (1 << h) - 1;
        ll sum = 0;
        vector<array<ll, 2>> dep2;
        for (int i = 1; i <= n; ++i)
        {
            sum += query(i, 1);
        }
        for (ll i = 1; i < n; ++i)
        {
            if (query(i, h + 1) == 0)
            {
                dep2.push_back({query(i, h), i});
            }
            if (dep2.size() == 3)
            {
                break;
            }
        }
        if (dep2.size() == 2)
        {
            dep2.push_back({query(n, h), n});
        }
        sort(dep2.begin(), dep2.end());
        ll sum3 = query(dep2[0][1], 2);
        return (sum + 2 * (dep2[1][0] + dep2[2][0]) + (query(dep2[1][1], 1) + query(dep2[2][1], 1) - sum3) / 2) / 3;
    }
} // namespace hother

long long solve(int, int h)
{
    mp.clear();
    if (h == 2)
    {
        return h2::solve(h);
    }
    else if (h == 3)
    {
        return h3::solve(h);
    }
    else if (h == 4)
    {
        return h4::solve(h);
    }
    else if (h == 5)
    {
        return h5::solve(h);
    }
    else if (h == 6)
    {
        return h6::solve(h);
    }
    else if (h == 7)
    {
        return h7::solve(h);
    }
    else if (h == 8)
    {
        return h8::solve(h);
    }
    else
    {
        return hother::solve(h);
    }
}
// #define DEBUG
#ifndef ONLINE_JUDGE
#include <algorithm>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <iomanip>
namespace
{
    constexpr int H = 18, N = 1 << H;
    constexpr int MAX_N = 1e6;
    constexpr int FULL_SCORE[5] = {0, 6, 13, 21, 60};
    int subtask, current_testcase;
    void report_result(int score, const std::string &msg)
    {
        int full_score = FULL_SCORE[subtask];
        double real_score = score / 100.0 * full_score;
        std::cerr << std::fixed << std::setprecision(2);
        std::cerr << "Score: " << real_score << " / " << full_score << " (" << score << "%)" << std::endl;
        std::cerr << msg;
        if (current_testcase)
            std::cerr << " (testcase " << std::to_string(current_testcase) << ")";
        std::cerr << std::endl;
        exit(0);
    }
    void report_fail(const std::string &msg, bool invalid_input = true)
    {
        std::string msg_prefix = invalid_input ? "Invalid Input: " : "";
        report_result(0, "Grader Internal Error. " + msg_prefix + msg);
    }
    char buf[1 << 26], *buf_cur = buf, *buf_eof;
    inline char getchar()
    {
        if (buf_cur == buf_eof)
            report_fail("Read EOF, expected integer.");
        return *(buf_cur++);
    }
    inline int read_integer(int min_v, int max_v)
    {
        long long val = 0;
        char c = getchar();
        while (!isdigit(c))
            c = getchar();
        while (isdigit(c))
        {
            val = val * 10 + c - '0';
            if (val > max_v)
                report_fail("Integer violates the range [" + std::to_string(min_v) + ", " + std::to_string(max_v) + "]");
            c = getchar();
        }
        if (val < min_v)
        {
            report_fail("Integer " + std::to_string(val) + " violates the range [" + std::to_string(min_v) + "," + std::to_string(max_v) + "]");
        }
        return val;
    }

    int T, h, n, p[N], w[N], dep[N];
    long long f[H * 2 - 1][N], s[N];
    int cost, cnt[N];

    inline long long calc(int u, int d)
    {
        if (dep[u] + d >= h)
            return 0;
        return s[((u + 1) << d) - 1] - s[(u << d) - 1];
    }
    void init()
    {
        for (int i = 1; i <= n; i++)
            s[i] = s[i - 1] + w[i];
        for (int d = 1; d <= h * 2 - 2; d++)
        {
            for (int u = 1; u <= n; u++)
            {
                long long &sum = f[d][u] = calc(u, d);
                int min_jump = std::max(d - (h - 1 - dep[u]) - 2, 0) / 2;
                for (int x = u >> min_jump, i = d - 1 - min_jump; x > 1 && i >= 0; x >>= 1, i--)
                {
                    if (i)
                        sum += calc(x ^ 1, i - 1);
                    else
                        sum += w[x >> 1];
                }
            }
        }
    }
}

long long ask(int u, int d)
{
    cost++, cnt[u]++;
#ifdef DEBUG
    std::cerr << "Testcase " << current_testcase << ": Query u = " << u << ", d = " << d;
#endif
    if (cost > n * 5)
    {
#ifdef DEBUG
        std::cerr << std::endl;
#endif
        report_result(0, "Too many queries");
    }
    if (cnt[u] > 5)
    {
#ifdef DEBUG
        std::cerr << std::endl;
#endif
        report_result(0, "Too many queries on u = " + std::to_string(u));
    }
    if (u < 1 || u > n || d <= 0 || d > 1E9)
    {
#ifdef DEBUG
        std::cerr << std::endl;
#endif
        report_result(0, "Invalid query");
    }
    long long ans = d > h * 2 - 2 ? 0 : f[d][p[u]];
#ifdef DEBUG
    std::cerr << ", return " << ans << std::endl;
#endif
    return ans;
}

int main()
{
    buf_eof = buf + fread(buf, 1, 1 << 25, stdin);
    for (int i = 2; i < N; i++)
        dep[i] = dep[i / 2] + 1;
    subtask = read_integer(1, 4), T = read_integer(1, 1e5);
    int final_score = 100, final_case = -1;
    int sum_n = 0;
    for (int c = 1; c <= T; c++)
    {
        current_testcase = c;
        h = read_integer(2, 18);
#ifdef DEBUG
        std::cerr << "Testcase " << c << ": Start h = " << h << std::endl;
#endif
        n = (1 << h) - 1;
        sum_n += n;
        if (sum_n > MAX_N)
            report_fail("Sum of n exceeds 1e6");
        std::fill_n(cnt + 1, n, -1), cost = 0;
        for (int i = 1; i <= n; i++)
        {
            p[i] = read_integer(1, n);
            if (cnt[p[i]] != -1)
                report_fail("Invalid permutation");
            cnt[p[i]] = 0;
        }
        for (int i = 1; i <= n; i++)
            w[i] = read_integer(1, 1e9);
        init();
        long long jans = 0, pans = solve(subtask, h);
        for (int i = 1; i <= n; i++)
            jans += w[i];
        if (jans != pans)
            report_result(0, "When h=" + to_string(h) + "\nRead " + std::to_string(pans) + ", expected " + std::to_string(jans));
        int max_cnt = *std::max_element(cnt + 1, cnt + 1 + n);
        if (max_cnt > 5)
            report_fail("Exceed 5 times limit on each");
        int score;
        if (cost * 4 <= 5 * n + 9)
            score = 100;
        else if (cost * 4 <= 5 * n + 13)
            score = 99;
        else if (cost * 4 <= 5 * n + 17)
            score = 98;
        else if (cost * 8 <= 11 * n + 19)
            score = 88;
        else if (cost * 2 <= 3 * n + 5)
            score = 76;
        else if (cost * 8 <= 13 * n + 21)
            score = 64;
        else if (cost * 4 <= 7 * n + 11)
            score = 52;
        else if (cost * 8 <= 15 * n + 23)
            score = 40;
        else if (cost <= 2 * n + 3)
            score = 32;
        else if (cost <= 3 * n + 5)
            score = 24;
        else if (cost <= 4 * n + 5)
            score = 16;
        else if (cost <= 5 * n)
            score = 8;
        else
            report_fail("Contestant unexpectedly used more than 5n queries.");
#ifdef DEBUG
        std::cerr << "Testcase " << c << ": Used " << cost << " queries, got " << score << "% score" << std::endl;
#endif
        if (score < final_score)
        {
            final_score = score;
            final_case = current_testcase;
        }
    }
    current_testcase = 0;
    if (final_score == 100)
        report_result(100, "Correct");
    else
    {
        current_testcase = final_case;
        report_result(final_score, "Partially correct");
    }
    return 0;
}
#endif
```

嘻嘻，ULR 赛时码了 $17K$。
