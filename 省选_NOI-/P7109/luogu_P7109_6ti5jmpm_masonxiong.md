:::info[简要题面]
有 $n(2\le n\le 1000)$ 个水缸，第 $i$ 个水缸的容积为 $i$，初始水量 $a_i(0\le a_i\le i)$。你的任务是确定每个水缸的初始水量。

提供函数 `pourWater(i, j)`，调用后会从第 $i$ 个水缸向第 $j$ 个水缸倒水，直到第 $i$ 个水缸为空或第 $j$ 个水缸为满，函数返回"操作后第 $j$ 个水缸是否为满"。若 $i=j$ 则直接返回第 $j$ 个水缸是否为满。此函数至多调用 $20000$ 次。
:::

如果我们在确定某个水缸的初始水量 $a_x$ 时其它水缸均为空，那么我们可以类比"猜数"在 $2\log(x+1)$ 次操作内确定 $a_x$，这将用到编号 $[1,x)$ 的水缸，于是我们按编号从小到大对于每个水缸确定它的初始水量。

设当前待确定的水缸为 $x$，先二分一次确定 $a_x$ 然后将水缸 $x$ 清空以便后续确定。我们使用尚未确定初始水量的水缸来清空水缸 $x$，维护指针 $i$ 指向编号最大的未满水缸，记录 $c_i$ 表示水缸 $i$ 用于清空其它水缸获得的水量。

从水缸 $x$ 向水缸 $i$ 倒水，若操作后水缸 $i$ 不满则清空成功，$c_i\gets c_i+a_x$ 然后 $x\gets x+1$ 确定下一个水缸；则说明水缸 $x$ 剩余一些水，再二分一次确定剩余水量 $a'_x$，此时有 $a_i=i-c_i$ 然后 $i\gets i-1$ 继续清空水缸 $x$。

每次二分必定能确定某个初始水量，总操作次数 $2n\log n$，时间复杂度 $\mathcal O(n\log n)$。

:::info[code]
```cpp
#include <bits/extc++.h>

auto pourWater(unsigned i, unsigned j) -> bool {
    bool result;
    std::cout << "? " << ++i << ' ' << ++j << std::endl;
    std::cin >> result;
    return result;
}

auto main() -> int {
    std::cin.tie(nullptr)->sync_with_stdio(false);

    unsigned n;
    std::cin >> n;

    std::vector<unsigned> answer(n), extra(n);
    for (auto x = 0U, i = n; x != i; ++x) {
        auto guess = [x]() -> unsigned {
            auto left = 0U, right = x + 2;
            while (right - left > 1) {
                auto middle = (left + right) / 2;
                ++((pourWater(x, --middle) ? left : right) = middle);
                middle != x && pourWater(middle, x);
            }
            return left;
        };

        if (i - x == 1) {
            answer[x] = guess() - extra[x];
        } else {
            for (auto remain = answer[x] = guess(); remain && i - x != 1; ) {
                if (!pourWater(x, --i)) {
                    extra[i++] += remain;
                    remain = 0;
                } else {
                    auto next = guess();
                    answer[i] = (i + 1) - (extra[i] += remain - next);
                    remain = next;
                }
            }
        }
    }

    std::cout << '!';
    for (auto element : answer)
        std::cout << ' ' << element;
    std::cout << std::endl;
}
```
:::
