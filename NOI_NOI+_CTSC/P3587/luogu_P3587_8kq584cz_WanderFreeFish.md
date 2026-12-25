## Overview

给定一个长度为 $n$ 的环形项链，每颗珠子是 $k$ 种颜色之一。需要在项链上切两刀，将项链分成两条链，要求**每种颜色的珠子只能出现在其中一条链中**。求满足条件的方案数量，以及切成的两段长度之差绝对值的最小值。

## Analysis

问题的关键在于如何判断两个切点是否满足条件：即每种颜色的珠子要么全部出现在第一段链中，要么全部出现在第二段链中。

我们可以考虑异或哈希，使得每种颜色只有所有值异或起来才等于 $0$，那么可以前面的随机选择，最后一项为该颜色之前出现过所有值的异或和。

一段区间 $[l,r]$ 的异或和为 $0$，当且仅当 $sum_{l - 1} = sum_r$ 时满足。其中 $sum$ 数组表示前缀异或和。

具体实现如下：

1. **预处理**：找到每种颜色最后的出现位置。
2. **离散化**：算出前缀异或和，对它的值进行离散化（也可以用映射，但是内存额外开销有点多，悠着点用）。
3. **统计答案**：找到所有异或和为 $0$ 的区间，则代表所有在该区间内出现的颜色全部都在这里。

第二问随便写个双指针就过去了。

## Code

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <random>
#include <chrono>
#include <unordered_map>

using ull = unsigned long long;
const int MAXN = 1e6 + 10;

static std::mt19937_64 rd(std::chrono::system_clock().now().time_since_epoch().count());

int n, k, tot, a[MAXN];
ull v[MAXN * 2], s[MAXN * 2];

std::vector <int> lp, bg, cur;
std::vector <ull> cx, disc;
std::vector <std::vector <int> > pm;


int abs (int x) {
    return x > 0 ? x : -x;
}

int calc (int cut, int r) {
    return abs((r - cut) - (cut - r + n));
}

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(0);
    
    std::cin >> n >> k;
    
    lp.resize(k + 1, 0);
    cx.resize(k + 1, 0);
    
    for (int i = 1; i <= n; i++) {
        std::cin >> a[i];
        lp[a[i]] = i;
    }

    for (int i = 1; i <= n; i++) {
        if (lp[a[i]] != i) {
            v[i] = rd();
            cx[a[i]] ^= v[i];
        }
        else v[i] = cx[a[i]];
    }
    
    for (int i = n + 1; i <= n * 2; i++)
        v[i] = v[i - n];
    
    for (int i = 1; i <= n * 2; i++)
        s[i] = s[i - 1] ^ v[i];
    
    disc.reserve(n * 2 + 1);
    for (int i = 0; i <= n * 2; i++)
        disc.push_back(s[i]);
    std::sort(disc.begin(), disc.end());
    disc.erase(std::unique(disc.begin(), disc.end()), disc.end());
    tot = disc.size();
    
    for (int i = 0; i <= n * 2; i++) {
        s[i] = std::lower_bound(disc.begin(), disc.end(), s[i]) - disc.begin();
    }
    
    pm.resize(tot + 1);
    bg.resize(tot + 1, 0);
    cur.resize(tot + 1, 0);
    
    for (int i = 1; i <= n; i++)
        pm[s[i]].push_back(i);
    
    ull ans = 0;
    int mn = n;
    
    for (int i = n + 1; i <= n * 2; i++) {
        ull cs = s[i];
        
        while (bg[cs] < pm[cs].size() && pm[cs][bg[cs]] <= i - n) {
            bg[cs]++;
        }
        
        cur[cs] = std::max(cur[cs], bg[cs]);
        
        ans += pm[cs].size() - bg[cs];
        
        int d = (n + 1) / 2;
        while (cur[cs] < pm[cs].size() - 1) {
            if (pm[cs][cur[cs] + 1] <= i - d)
                cur[cs]++;
            else break;
        }
        
        if (cur[cs] < pm[cs].size())
            mn = std::min(mn, calc(pm[cs][cur[cs]], i));
        if (cur[cs] < pm[cs].size() - 1)
            mn = std::min(mn, calc(pm[cs][cur[cs] + 1], i));
        
        pm[cs].push_back(i);
    }
    
    std::cout << ans / 2 << " " << mn;
    
    return 0;
}
```

## Others

请注意，本题内存限制格外的严苛，我开始用 map 都过不去，还是手写离散化才卡过的。

我的时间复杂度好像有点高，可能是因为离散化吧。我写了另一种做法快了 $5$ 倍之多。
