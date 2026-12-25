根据题意，设 $f_i$ 表示权值为 $i$ 的『完美平衡树』的数量，有

$$f_i=\sum\limits_{2\le k\le n}{f_{\left\lfloor\frac{i}{k}\right\rfloor}},f_1=1$$

显然可以借助记忆化写出暴力实现，然后 T 飞。

容易想到将递推式进行变换，从而找出其中数据之间的关联，降低计算次数。

显然在某段区间内这个式子的值一定，该区间的左右边界 $[l,r]$ 有（推导给个[链接](https://zhuanlan.zhihu.com/p/617878247)）

$$r=\left\lfloor\frac{n}{\left\lfloor\frac{n}{l}\right\rfloor}\right\rfloor$$

但是因为 $n$ 十分大，一个一个推仍然容易超时（代码实现中必须要用 `unordered_map`，显然死因是大常数），类似杜教筛，预处理一部分 $f_i$，取边界值为 $\sqrt{10^9}=31622$，不吸氧最坏 848 ms（有一篇题解给出的边界值为 $50000$，最坏 886 ms）。

```cpp
#include <iostream>
#include <unordered_map>

#define int long long

using namespace std;

const int N = 31622;

int n;
int store[N + 5];
// 标准的数组开不到 1e9
unordered_map<int, int> f;

static inline int F(int w)
{
    if (w < N) {
        return store[w];
    }
    if (f.count(w)) {
        return f[w];
    }
    int res = 0;
    for (int l = 2; l <= w;) {
        int r = w / (w / l);
        res += F(w / l) * (r - l + 1);
        l = r + 1;
    }
    return f[w] = res;
}

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    store[1] = 1;
    for (int w = 2; w < N; ++w) {
        for (int l = 2; l <= w;) {
            int r = w / (w / l);
            store[w] += store[w / l] * (r - l + 1);
            l = r + 1;
        }
    }
    cin >> n;
    cout << F(n) << endl;
    return 0;
}
```
