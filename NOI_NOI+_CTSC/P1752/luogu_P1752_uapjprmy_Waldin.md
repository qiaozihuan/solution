**需要注意：这 $n$ 个人中可能存在既不挑剔也不贫穷的人。**
### 思路分析
首先，要让要来的周数最少，肯定要让每个人每周都点之前没点过的菜——不能出现不点或者重复点同一道菜的情况，不然一定不优。

然后，容易发现**答案具有单调性**，所以考虑二分答案——二分要来的周数。

接下来考虑如何判断某个要来的周数是否可行。设当前考虑的要来的周数为 $ans$，那么 $ans$ 显然可以直接看成是每个人可以点的总菜数——**不再考虑时间问题**。

然后这里显然可以贪心：先每次让挑剔的人们中最挑剔的那个还没点菜的人点他能点的菜中，价格最贵的 $ans$ 个。然后再每次让贫穷的人们中最富有的那个还没点菜的人点剩下的菜中他能点的价格最贵的 $ans$ 个。最后如果发现既不挑剔也不贫穷的人数 $\times ans\ge$ 最后剩余菜的数量，那么这个答案可行；否则就不行。
### 代码实现
二分答案的时间复杂度为 $\text O(\log m)$；贪心部分可以用**排序加二叉堆**实现：二叉堆的时间复杂度为 $\text O(m\log m)$，对挑剔和贫穷的人们排序的时间复杂度因为 $n\log n\,$比$\,p\log p+q\log q$ 增长快，所以取 $\text O(n\log n)$，对菜排序的时间复杂度为 $\text O(m\log m)$；遍历挑剔和贫穷的人们的时间复杂度为 $\Theta(n)$。故总时间复杂度为 $\text O[n\log n+m\log m+(m\log m+n)\log m]$。

具体可以参考以下实现：
```cpp
#include <bits/stdc++.h>
using namespace std;

#define typeof(...) __decltype(__VA_ARGS__)
constexpr size_t MAXn = 5e4, MAXm = 2e5;

#ifndef _getchar_nolock
#define _getchar_nolock getchar_unlocked
#endif
class FastIn_Base {
public:
    template<typename _Ty>
    FastIn_Base& operator>>(_Ty& __restrict__ int_var) noexcept {
        int c; bool f;
        if (is_signed<_Ty>::value)
            f = false;
        while (!isdigit(c = _getchar_nolock()))
            if (is_signed<_Ty>::value && c == 45)
                f = true;

        int_var = c - 48;
        while (isdigit(c = _getchar_nolock()))
            int_var = int_var * 10 + (c - 48);

        if (is_signed<_Ty>::value && f)
            int_var = -int_var;
        return *this;
    }
};
#define intIn ((FastIn_Base) {})
#define cin intIn

// 菜
class Dish {
public:
    unsigned long dainty;  // 美味度
    unsigned long price;  // 价格

    constexpr bool operator<(const Dish& y) const noexcept {
        return dainty > y.dainty;
    }
};

int main(void) noexcept {
    Dish dishes[MAXm];  // 菜们
    unsigned short n, p, q;
    unsigned long m,
        picky[MAXn],  // 挑剔的人能接受的菜的美味度的下限
        poor[MAXn];  // 贫穷的人能点的菜的价格的上限
    cin >> n >> m >> p >> q;
    for (typeof(m)i = 0; i < m; ++i)
        cin >> dishes[i].dainty >> dishes[i].price;
    for (typeof(p)i = 0; i < p; ++i)
        cin >> picky[i];
    for (typeof(q)i = 0; i < q; ++i)
        cin >> poor[i];
    sort(dishes, dishes + m);
    sort(picky, picky + p, greater<>());
    sort(poor, poor + q, greater<>());

    typeof(m)l = 1, r = m, ans = 0;
    while (l <= r) {
        auto mid = (l + r) / 2;
        priority_queue<unsigned long> h;
        typeof(m)cnt = 0;
        for (typeof(p)i = 0; i < p; ++i) {
            while (cnt < m && dishes[cnt].dainty >= picky[i]) {
                h.push(dishes[cnt].price);
                ++cnt;
            }
            for (auto j = mid; !h.empty() && j--; h.pop());
        }

        while (cnt < m) {
            h.push(dishes[cnt].price);
            ++cnt;
        }

        cnt = 0;
        for (typeof(q)i = 0; i < q; ++i) {
            while (!h.empty() && h.top() > poor[i]) {
                ++cnt;
                h.pop();
            }
            for (auto j = mid; !h.empty() && j--; h.pop());
        }

        if (cnt + h.size() <= mid * (n - p - q)) {
            ans = mid;
            r = mid - 1;
        }
        else
            l = mid + 1;
    }
    if (ans)
        cout << ans;
    else
        cout << "-1";
    return 0;
}
```
