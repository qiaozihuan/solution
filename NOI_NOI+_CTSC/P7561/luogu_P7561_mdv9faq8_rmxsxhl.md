## 简述

看了目前的题解，要么是从曼哈顿距离转成切比雪夫距离再计算，要么是用 `KD-Tree` 等，还有对平面进行分治再计算的。这里提供一个很简单的做法，供大家参考。


## 平面最近点对

我们知道，在计算平面最近点对时，有一个简单的做法是：

- 先求任意一个点对的距离，获得初始的最小距离 $min\_dis$

- 对所有点，按 $x$ 从小到大的顺序排序，如果 $x$ 相等，再按 $y$ 从小到大。

- 按顺序遍历所有点，

  - 对于已经遍历过的点，放在一个先按 $y$ 再按 $x$ 排序的 `set` 里

  -  当遍历到第 $i$ 个点时，获得 `set` 里区间 $[pt[i].y - min\_dis, pt[i].y + min\_dis]$ 的所有点：
 
      - 如果此点距离 $pt[i].x$ 超过 $min\_dis$ ，从 `set` 删除
      - 否则此点与 $pt[i]$ 计算距离，是否可以替代 $min\_dis$
  - 把第 $i$ 点放进 `set` 
- 直到所有点遍历完成，最小点对也计算出来了

## 题解

本题也是同样思路，只是把所有计算过的点对的距离放入
一个优先队列。

如果优先队列的个数不足 $K$ ，那么我们要跟 `set` 里所有点进行计算

如果优先队列的个数达到 $K$ ，那么我们把第 $K$ 个距离，也就是优先队列的 $top$ 值( $lim$ )当作之前平面点对的 $min\_dis$ 一样，删除 $x$ 差距过大的点，只跟 $y$ 距离范围在 $lim$ 之内的点计算。

## 参考代码 

```cpp
#include <algorithm>
#include <numeric>
#include <vector>
#include <queue>
#include <string>
#include <iostream>
#include <map>
#include <set>
#include <iomanip>
#include <cmath>
#include <cstring>
#include <cstdlib>
#include <bitset>

using namespace std;

typedef long long lld;

int getIt() {
    int ans = 0, sign = 1;
    char ch = getchar();
    while (!isdigit(ch)) {
        if (ch == '-') {
            sign = -sign;
        }
        ch = getchar();
    }
    while (isdigit(ch)) {
        ans = ans * 10 + ch - '0';
        ch = getchar();
    }
    return ans * sign;
}

const int kSiz = 2.5e5 + 10;
const lld kInf = 1e16 + 10;

struct Point {
    lld x, y;
    bool operator<(const Point& o) const {
        if (y != o.y) {
            return y < o.y;
        }
        return x < o.x;
    }
};

int N, K;
Point pt[kSiz];
lld ans[kSiz];
priority_queue<lld> pq;

bool cmp(const Point& a, const Point& b) {
    if (a.x != b.x) {
        return a.x < b.x;
    }
    return a.y < b.y;
}

void read() {
    N = getIt();
    K = getIt();
    for (int i = 1; i <= N; i++) {
        pt[i].x = getIt();
        pt[i].y = getIt();
    }
    sort(pt + 1, pt + 1 + N, cmp);
}

lld getLim() {
    if (pq.size() < K) {
        return kInf;
    }
    return pq.top();
}

void addResult(lld d) {
    pq.push(d);
    if (pq.size() > K) {
        pq.pop();
    }
}

lld dist(const Point& a, const Point& b) {
    lld d = abs(a.x - b.x);
    d += abs(a.y - b.y);
    return d;
}

void work() {
    set<Point> st;

    Point o = { 0 };
    for (int i = 1; i <= N; i++) {
        lld lim = getLim();
        o.y = pt[i].y - lim;
        auto it = st.lower_bound(o);
        while (it != st.end() && it->y <= pt[i].y + lim) {
            if (it->x < pt[i].x - lim) {
                it = st.erase(it);
            }
            else {
                lld d = dist(*it, pt[i]);
                if (d <= lim) {
                    addResult(d);
                    lim = getLim();
                }
                it++;
            }
        }
        st.insert(pt[i]);
    }

    while (!pq.empty()) {
        ans[pq.size()] = pq.top();
        pq.pop();
    }
    for (int i = 1; i <= K; i++) {
        printf("%lld\n", ans[i]);
    }
}

int main() {
    std::ios::sync_with_stdio(false);
    std::cin.tie(0), std::cout.tie(0);

    // freopen("test.in", "r", stdin);

    read();
    work();

    return 0;
}
```

----

[目前的最优解](https://www.luogu.com.cn/record/227693097)  374ms
