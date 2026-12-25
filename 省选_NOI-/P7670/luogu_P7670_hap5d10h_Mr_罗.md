# 题解 [P7670 [JOI2018] Snake Escaping](https://www.luogu.com.cn/problem/P7670)

[TOC]

## Part -1

update on 2024/1/30 进行了一下细节的微调。（$\times2$，辛苦了管理员）

update on 2024/2/5 改掉了两个 bug。

## Part 0

~~每一道黑题的通过都值得庆祝【撒花】~~

提供一种比题解区目前所有题解都简便的高维前缀和写法，并解释一些细节。

如果只想看本题题解，请跳过 Part 2，这个子目是介绍高维前缀和的。

## Part 1

首先发现虽然 $\mathcal{O}(q2^n)$ 会炸，但 $\mathcal{O}(q2^{n/3})$ 可以过，于是~~一点也不自然地~~考虑抽屉原理（也可以叫鸽巢原理~~咕咕咕~~），即三种字符出现次数最少的那个不会出现超过 $\dfrac{n}{3}$ 次。

然后就像众大佬说的那样，设 $a,b,c$ 分别为 $T_d$ 中字符 `0,1,?` 的个数，讨论其中的最小值：

- 若 $c$ 最小，直接暴力枚举每个 `?` 处填什么（`0` 或 `1`），$\mathcal{O}(2^c)$。
- 若 $a$ 最小，考虑容斥：将所有 `0` 变成 `1` 或 `?`，容斥掉 `0` 变成 `1` 的贡献。
- 若 $b$ 最小，类似于上一种情况处理。

现在问题变成如何求 $a=0$ 或 $b=0$ 的情况以及如何容斥。

不过，有一个前置知识亟待解决。

## Part 2 高维前缀和

粽锁粥汁，前缀和有容斥的写法，例如：

二维：

```cpp
for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n; j++)
        s[i][j] = s[i-1][j] + s[i][j-1] - s[i-1][j-1] + a[i][j];
        // 容斥指这一坨
}
```

三维：

```cpp
for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n; j++)
    {
        for (int k = 1; k <= n; k++)
            s[i][j][k] = s[i-1][j][k] + s[i][j-1][k] + s[i][j][k-1]
                       - s[i-1][j-1][k] - s[i-1][j][k-1] - s[i][j-1][k-1]
                       + s[i-1][j-1][k-1] + a[i][j][k];
            // 容斥指这一大坨
    }
}
```

然而这样肥肠不优雅。

考虑另一种思路：一次把一个维度累加起来，下一次累加下一个维度，这样就把之前的维度都累加起来了；如此重复，就可以统计出来了。

~~说不明白，请自行感悟。~~

于是我们可以这样写三维前缀和：

```cpp
for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n; j++)
    {
        for (int k = 1; k <= n; k++)
            s[i][j][k] = s[i][j][k - 1] + a[i][j][k];
    }
}
for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n; j++)
    {
        for (int k = 1; k <= n; k++)
            s[i][j][k] += s[i][j - 1][k];
    }
}
for (int i = 1; i <= n; i++)
{
    for (int j = 1; j <= n; j++)
    {
        for (int k = 1; k <= n; k++)
            s[i][j][k] += s[i - 1][j][k];
    }
}
```

更进一步：对于如下所定义的子集和
$$\operatorname{sum}(S)=\sum_{T\subseteq S}\operatorname{val}(T)$$

可以当作 $|S|$ 维前缀和，每一维度有两个可能的取值（对应 $S$ 中维度对应的值取或不取）。利用状压，可以这么写：

```cpp
for (int i = 1; i <= n; i++)
{
    for (int st = 0; st < (1 << n); st++)
    {
        if ((st >> (i - 1)) & 1)
            s[st] += s[st ^ (1 << (i - 1))];
    }
}
```

就很快乐。

## Part 3

回来解决原题剩下的三个问题。

### 处理 $a=0$ 的情况

现在剩下了一堆 `1` 和 `?`，考虑到 `?` 可以填 `0` 或 `1`，也就是说 `?` 的贡献为 `0` 的贡献加上 `1` 的贡献。

注意到可以把这个贡献当成一个后缀和，具体来说把 `?` 当作 `0` 求高维后缀和，这样就自然包括了 `?` 为 `0` 或 `1` 的情况。

### 处理 $b=0$ 的情况

类似，把 `?` 换成 `1` 求高维前缀和。

### 容斥

首先举个例子：把 $3$ 个 `0` 换成 `?` 或 `1`：

```
??? : 000 001 010 011 100 101 110 111
??1 : 001 011 101 111
?1? : 010 011 110 111
...
111 : 111
```

于是贡献是：

```
??? + ??1 + ?1? + 1?? - ?11 - 1?1 - 11? + 111
```

（不信自己试试）

其实本质就是
$$\textsf{全不选}=\textsf{全部随便}-\textsf{仅强制选一个}+\textsf{仅强制选两个}-\cdots$$

~~反正容斥是说不明白的，自己领悟叭~~

## Part 4

正如那句名言：

$$\mathcal{T}\textsf{alk is cheap, }\mathcal{SHOW}\ \mathcal{ME}\textsf{ the }\Huge\mathscr{CODE}$$

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long

const int N = 25, K = (1 << 20) + 10;
int n, m, ans;
char s[K], c[N];
int sp[K], ss[K];
vector<int> v0, v1, v2;

void init()
{
    for (int i = 0; i < (1 << n); i++)
        sp[i] = ss[i] = s[i] - '0';
    for (int i = 0; i < n; i++)
    {
        for (int st = 0; st < (1 << n); st++)
        {
            if ((st >> i) & 1)
                sp[st] += sp[st ^ (1 << i)];
        }
    }
    for (int i = 0; i < n; i++)
    {
        for (int st = 0; st < (1 << n); st++)
        {
            if (!((st >> i) & 1))
                ss[st] += ss[st ^ (1 << i)];
        }
    }
    #ifdef cooluo
    for (int st = 0; st < (1 << n); st++)
        printf ("init: %d: %d %d\n", st, sp[st], ss[st]);
    #endif
}

int main()
{
    // freopen ("Test.in", "r", stdin);
    // freopen ("Test.out", "w", stdout);
    
    scanf ("%d%d", &n, &m);
    scanf ("%s", s);
    init();
    while (m--)
    {
        v0.clear();
        v1.clear();
        v2.clear();
        scanf ("%s", c);
        reverse (c, c + n);
        int bs = 0;
        for (int i = 0; i < n; i++)
        {
            if (c[i] == '0')
                v0.push_back (i);
            else if (c[i] == '1')
            {
                v1.push_back (i);
                bs |= (1 << i);
            }
            else
                v2.push_back (i);
        }
        int c0 = v0.size();
        int c1 = v1.size();
        int c2 = v2.size();
        ans = 0;
        #ifdef cooluo
        printf (" - %d %d %d\n", c0, c1, c2);
        #endif
        int mn = min (min (c0, c1), c2);
        if (c2 == mn)
        {
            for (int st = 0; st < (1 << c2); st++)
            {
                int ba = bs;
                for (int i = 0; i < c2; i++)
                    ba |= (((st >> i) & 1) << v2[i]);
                ans += s[ba] - '0';
                #ifdef cooluo
                printf (" | %d: %d\n", st, ba);
                #endif
            }
        }
        else if (c0 == mn)
        {
            for (int st = 0; st < (1 << c0); st++)
            {
                int ba = bs;
                int op = 1;
                for (int i = 0; i < c0; i++)
                {
                    int bt = ((st >> i) & 1);
                    ba |= (bt << v0[i]);
                    op ^= bt;
                }
                if (op)
                    ans += ss[ba];
                else
                    ans -= ss[ba];
            }
        }
        else
        {
            bs = 0;
            for (int i = 0; i < n; i++)
                bs |= ((c[i] == '?') << i);
            #ifdef cooluo
            printf (" ~ %d\n", bs);
            #endif
            for (int st = 0; st < (1 << c1); st++)
            {
                int ba = bs;
                int op = 1;
                for (int i = 0; i < c1; i++)
                {
                    int bt = ((st >> i) & 1);
                    ba |= (bt << v1[i]);
                    op ^= (bt ^ 1);
                }
                if (op)
                    ans += sp[ba];
                else
                    ans -= sp[ba];
            }
        }
        printf ("%d\n", ans);
    }
    return 0;
}
/*

2^{#?} : ? -> 0/1
2^{#0} : 0 -> ? => (?) - (1)
2^{#1} : 1 -> ? => (?) - (0)

00:
- 11
| 11
- 1?
| 10
| 11
- ?1
| 01
| 11
- ??
| 00
| 01
| 10
| 11

??-?1-1?+11

000:
- 111
| 111
- 11?
| 110 111
- 1?1
| 101 111
- ?11
| 011 111
- 1??
| 100 101 110 111
- ?1?
| 010 011 110 111
- ??1
| 001 011 101 111
- ???
| 000 001 010 011 100 101 110 111

+ 000 001 010 011 100 101 110 111
-     001 010 011 100 101 110 111
- 011 111 101 110 111
+ 011 111 101 110 111
+ 111
- 111

*/
```

## Part 5 闲话

刚刚 [Galois_Field_1048576](https://www.luogu.com.cn/user/360265) 大佬指出这是 FWT-OR，反正我也不懂 ╮(╯▽╰)╭
