# [P5607 の题解](https://www.luogu.com.cn/problem/P5607)

**这是一篇 $80pts$ 的题解。**

其实是因为想不出更好的正解，但我认为这个偏解的卡常经验还是很有一点帮助的，故作此篇。

交了 $85$ 发才拿下的，卡了一堆常，感觉好浪费评测资源。

其实是我想歪了，搞了个看起来很像根号分治的算法，就差指令集大佬了也来卡常了。其实加个真正的根号分治就过了。

## 实现

怎么做到的呢？

考虑根号分治（或分段乱搞）。

首先先设一个阈值 $B$，把所有集合的种类分成两类：大小小于等于阈值的和大小大于阈值的。

对于前一种，我们开若干个 `vector`，对于后一种，我们开若干个 `bitset`。

统计答案时也很简单，如果其中有用 `vector` 的，直接扔进一个 `bitset`，然后用 `bitset.count()` 统计答案。

## 复杂度分析

这里设有 $a$ 个插入，$b$ 个查询，$N$ 为值域，$B$ 为阈值，那么最多有 $\dfrac{a}{B}$ 个 `bitset`。

因为 $a+b=m$，且插入是 $O(1)$ 的，不管他。

接下来考虑查询复杂度，很明显是 $O(\dfrac{N}{\omega})$ 的。

那么总的复杂度就是 $O(a+b(\dfrac{N}{\omega}))$，空间是 $O(m+\dfrac{a}{B}\times\dfrac{N}{\omega})$。

综合考虑**时空**，令 $B=250,N=10^5$，实现优秀的话能拿到 $[20,34]\cup[60,70]$ 中的某一个的分数。

**真的**不能再进一步了吗？

## 卡常

> 前进！前进！！！不择手段地前进！！！ —— 托马斯·维德

首先，我们值域 $N$ 只能开到 $10^5$，万一题目给个更大的值不就炸了吗？

因为是离线，直接全部读下来哈希。

其实哈希的优化是很大的，例如在莫队中，哈希可以让部分数连续起来，减少指针的跳跃，自然会快。

输入量和输出量都不小，那就再加一个 `fread/fwrite` 的快快读。

然后你就有了 $[68,76]$ 中的某一个分数。

我们还可以更进一步，比如手写一个 `bitset`，用 `unsigned long long` 压位，只用支持 `set` 和 `count` 两个操作，还是很好打的，这样 $\omega=64$，能比标准库的快那么一点儿。

不过，这样优化后，我们还是只能拿到 $76$ 分。

还能怎么办？

### 循环展开

因为考虑到评测姬很厉害，而我们每次使用 `bitset` 都一次处理 $64$ 位，还是太低效了。

所以我们考虑用循环展开。

两个两个 `unsinged long long` 一起算，这样比 `__int128` 还要快（因各计算机性能而异）。

太棒了，历经千辛万苦，包括但不限于人肉二分，我们拿下了 $80$ 分，应该是得分最高的暴力了。

其实还可以用这个打法抢最优解。

## code

可见写题解的人的精神状态。

代码中值域是 $A$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

const int N = 1e6 + 10;
const int B = 250;
const int A = 1e5;
const int C = 4e3;

namespace FastIO
{
    char buf[1 << 10], buf2[1 << 21], a[21], *p1 = buf, *p2 = buf, hh = '\n';
    int p, p3 = -1;
    void read() {}
    void print() {}
    inline int getc()
    {
        return p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 10, stdin), p1 == p2) ? EOF : *p1++;
    }
    inline void flush()
    {
        fwrite(buf2, 1, p3 + 1, stdout), p3 = -1;
    }
    inline void read(int &x)
    {
        x = 0;
        char ch = getc();
        while (!isdigit(ch))
        {
            ch = getc();
        }
        while (isdigit(ch))
        {
            x = (x << 1) + (x << 3) + (ch ^ '0');
            ch = getc();
        }
    }
    inline void print(int x)
    {
        if (p3 > 1 << 21)
        {
            flush();
        }
        do
        {
            a[++p] = x % 10 + 48;
        } while (x /= 10);
        do
        {
            buf2[++p3] = a[p];
        } while (--p);
        buf2[++p3] = hh;
    }
}
#define read FastIO::read

const int SIZ = 1600;
struct Bitset
{
    using ull = unsigned long long;

    ull bit[SIZ];
    void reset()
    {
        memset(bit, 0, sizeof(ull) * SIZ);
    }
    void set(const int &x)
    {
        bit[x >> 6] |= (1ULL << (x & 63));
    }
    Bitset operator|(const Bitset &b) const
    {
        Bitset res;
        for (int i = 0; i != SIZ; i += 2)
        {
            res.bit[i] = bit[i] | b.bit[i];
            res.bit[i + 1] = bit[i + 1] | b.bit[i + 1];
        }
        return res;
    }
    int count() const
    {
        int res = 0;
        for (int i = 0; i != SIZ; i += 2)
        {
            res += __builtin_popcountll(bit[i]);
            res += __builtin_popcountll(bit[i + 1]);
        }
        return res;
    }
};

int m, ans, cntvc, cntvl;
int cvc[N], cvl[N], in[N][3], sz[N];
pair<int, int> id[N];
Bitset bs[C], tmp;
vector<int> vc[N];

signed main()
{
    read(m);
    for (int i = 1; i <= m; ++i)
    {
        read(in[i][0]), read(in[i][1]), read(in[i][2]);
        if (in[i][0] == 1)
        {
            cntvc += !cvc[in[i][1]], cvc[in[i][1]] = 1;
            cntvl += !cvl[in[i][2]], cvl[in[i][2]] = 1;
        }
        else
        {
            cntvc += !cvc[in[i][1]], cvc[in[i][1]] = 1;
            cntvc += !cvc[in[i][2]], cvc[in[i][2]] = 1;
        }
    }
    for (int i = 1; i <= m; ++i)
    {
        cvc[i] += cvc[i - 1], cvl[i] += cvl[i - 1];
    }
    for (int i = 1; i <= m; ++i)
    {
        if (in[i][0] == 1)
        {
            in[i][1] = cvc[in[i][1]], in[i][2] = cvl[in[i][2]];
            ++sz[in[i][1]];
        }
        else
        {
            in[i][1] = cvc[in[i][1]], in[i][2] = cvc[in[i][2]];
        }
    }
    int idvc = 0, idbs = 0;
    for (int i = 1; i <= cntvc; ++i)
    {
        if (sz[i] <= B)
        {
            id[i] = {0, ++idvc};
        }
        else
        {
            id[i] = {1, ++idbs};
        }
    }
    for (int i = 1; i <= m; ++i)
    {
        if (in[i][0] == 1)
        {
            if (id[in[i][1]].first == 0)
            {
                vc[id[in[i][1]].second].push_back(in[i][2]);
            }
            else
            {
                bs[id[in[i][1]].second].set(in[i][2]);
            }
        }
        else
        {
            if (id[in[i][1]].first == 0)
            {
                if (id[in[i][2]].first == 0)
                {
                    tmp.reset();
                    for (int &j : vc[id[in[i][1]].second])
                    {
                        tmp.set(j);
                    }
                    for (int &j : vc[id[in[i][2]].second])
                    {
                        tmp.set(j);
                    }
                }
                else
                {
                    tmp = bs[id[in[i][2]].second];
                    for (int &j : vc[id[in[i][1]].second])
                    {
                        tmp.set(j);
                    }
                }
            }
            else
            {
                if (id[in[i][2]].first == 0)
                {
                    tmp = bs[id[in[i][1]].second];
                    for (int &j : vc[id[in[i][2]].second])
                    {
                        tmp.set(j);
                    }
                }
                else
                {
                    tmp = bs[id[in[i][1]].second] | bs[id[in[i][2]].second];
                }
            }
            FastIO::print(tmp.count());
        }
    }
    FastIO::flush();

    return 0;
}
```

## 后记

多卡常。

因为值域开小了，所以终究是错解。

好看的是 $80$ 分是绿色的，而且所有测试点中没有 TLE，只有 WA 和 AC。

> 尽管无力回天，但：
>> 虫子从来没有被真正的战胜过。 ——史强
