### 题目摘要

给定 $m\isin[1\dots10^4]$个多重集合（multiset），第 $i\isin[1\dots m]$个集合有 $n_i\isin[1\dots500]$个元素。对于给定的任意两个多重集合，都要求它们的并中所有元素的中位数。

### 思路分析

首先对于中位数（median），有如下性质：考虑两个多重集合 $A=\{a_1,a_2,\dots,a_s\}$和 $B=\{b_1,b_2,\dots,b_t\}$，假设它们内部都是升序，且 $s$ 和 $t$ 都是偶数，那么对于它们的并中所有元素的中位数 $a_j$，以及 $B$ 中最后一个不大于 $a_j$ 的元素 $b_k$，有 $j+k=\dfrac{s+t}2$，变形得$(2j-s)+(2k-t)=0$。这样对于此题，就可以枚举每一条面作为 $a_j$，然后查找满足条件的 $B$。

查找过程显然可以枚举 $B$，然后遍历 $B$ 中所有的元素来找到 $k$，最后带入式子判断 $B$ 是否合法，但是现在需要考虑优化。先考虑如何优化 $k$ 的查找，发现如果 $a_j$ 是从窄到宽枚举的，那么 $b_k$ 就是 $B$ 中最近一次被枚举到的元素；再考虑如何用这个优化进一步优化 $B$ 的查找，发现此时 $2k-t$ 仅在枚举到 $B$ 中的元素时会发生改变，所以可以用桶来记录 $2k-t$ 为某个值的 $B$ 有哪些，然后每枚举到 $B$ 中的元素就把 $2k-t$ 增 $2$，最后桶内元素用链表（list）存储，便于快速删除。

### 代码实现

具体地，可以设每一条面都有一个权值，初始为$-1$，然后从窄到宽枚举每一条面，枚举到某一条面就把这条面的权值改为 $1$，此时 $2j-s$ 和 $2k-t$ 就变成了 $A$ 和 $B$ 内面的权值和，那么碗内面权值和与这条面所在碗内面的权值和的和为 $0$ 的碗就是 $B$。

最后对于 $s$ 或 $t$ 为奇数的情况，把判断条件改为$(2j-s)+(2k-t)=1$，也就是两碗面的碗内面权值和的和为 $1$ 即可。

总时间复杂度为 $\text O(m^2+nm\log nm)$。

示例代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;

#define typeof(...) __decltype(__VA_ARGS__)
constexpr size_t MAXm = 1e4, MAXn = 500;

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

class Bowl {
public:
    unsigned short siz;  // 属于该碗的面数
    list<unsigned short>* lt;  // 所属的链表
    list<unsigned short>::iterator pos;  // 在 *lt 中对应元素的迭代器
};

class Noodle {
public:
    unsigned long width;  // 宽度
    Bowl* bowl;  // 所属碗

    constexpr bool operator<(const Noodle& __restrict__ y) const noexcept {
        return width < y.width;
    }
};

int main(void) noexcept {
    ios::sync_with_stdio(false);
    #ifndef cin
    cin.tie(nullptr);
    #endif

    unsigned short m; cin >> m;
    Bowl bowls[MAXm];  // 碗们
    Noodle noodles[MAXm * MAXn];  // 面们
    unsigned long idx = 0;  // noodles[] 内的元素数量
    list<unsigned short> lts_BASE[2 * MAXn + 1];
    auto lts = &lts_BASE[MAXn];  // 碗内所有面的权值和为 i 的碗们
    for (typeof(m)i = 0; i < m; ++i) {
        cin >> bowls[i].siz;
        for (auto j = bowls[i].siz; j--;) {
            cin >> noodles[idx].width;
            noodles[idx++].bowl = bowls + i;
        }

        (bowls[i].lt = lts - bowls[i].siz)->push_front(i);  // 一开始，所有碗的碗内面权值和都为碗内面数的相反数
        bowls[i].pos = bowls[i].lt->begin();
    }

    sort(noodles, noodles + idx);
    unsigned long ans[MAXm]; memset(ans, 0x00, m * sizeof(*ans));
    for (typeof(idx)i = 0; i < idx; ++i) {
        unsigned short bowl = noodles[i].bowl - bowls;  // 当前枚举到的宽面所属的碗的编号

        // 当前枚举到的宽面的权值设为 1
        bowls[bowl].lt->erase(bowls[bowl].pos);
        (bowls[bowl].lt += 2)->push_front(bowl);
        bowls[bowl].pos = bowls[bowl].lt->begin();

        switch (bowls[bowl].lt - lts) {  // 如果当前碗的碗内面权值和为 0 或 1，那么一定会导致下面两个循环其中的一个，在其某次循环中出现 j = bowl 的情况，然后由于两次连续异或互相抵消，最终漏算了一碗面和自己混合时对答案产生的贡献，所以要在这里对这种情况再单独计算一次
        case 0:
        case 1:
            ans[bowl] ^= noodles[i].width + bowl * 2 + 2;
        }
        for (auto j : lts[lts - bowls[bowl].lt]) {  // 两碗面的碗内面权值和的和为 0
            auto tmp = noodles[i].width + bowl + j + 2;
            ans[bowl] ^= tmp; ans[j] ^= tmp;
        }
        for (auto j : lts[lts - bowls[bowl].lt + 1]) {  // 两碗面的碗内面权值和的和为 1
            auto tmp = noodles[i].width + bowl + j + 2;
            ans[bowl] ^= tmp; ans[j] ^= tmp;
        }
    }

    copy(ans, ans + m, ostream_iterator<unsigned long>(cout, "\n"));
    return 0;
}
```
