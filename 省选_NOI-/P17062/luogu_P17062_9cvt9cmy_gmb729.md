## 题意

给定 $k$ 个人和 $n$ 个数字 $1$ - $n$，要求构造 $k$ 颗骰子，每颗骰子至少有一面，所有骰子的面数之和恰好为 $n$，并且 $1$ - $n$ 不重不漏地分配到所有面上。每颗骰子投出每一面的概率相等。$k$ 个人各投一颗骰子后，点数最大者获胜。你需要让每个人获胜的概率相等。
若存在构造方案则输出任意一种，否则输出 NO。

## 思路

### 关键性质

所有骰子上的数字互不相同，因此每一局有且仅有一个胜者，不存在平局。要让每个人的获胜概率相等（均为 $1/k$），可以利用数字大小设计一个递归分配方案。

### 构造方法

定义函数 $f(k, n, o)$，表示从数字 $o+1$ 到 $o+n$ 中构造出 $k$ 颗骰子，返回一个二维数组。初始调用为 $f(k, n, 0)$。

1. $k = 1$：唯一的骰子包含全部 $n$ 个数字。
2. $k = 2$：
   - 第一颗骰子：${1, n}$（两面）。
   - 第二颗骰子：${2, 3, ..., n-1}$（$n-2$ 面）。
3. $k > 2$：
   - 第一颗骰子：取最小的 $k-1$ 个数字和最大的 $1$ 个数字，即 ${1, 2, ..., k-1, n}$（共 $k$ 面）。
   - 第 $2 - k$ 颗骰子：在剩余区间 $[k, n-1]$（共 $n-k$ 个数字）上递归调用 $f(k-1, n-k, k-1)$。

输出时，每行先输出该骰子的面数，再依次输出面上的数字（构造过程已保证从小到大）。

### 证明

- 第一颗骰子有 $1/k$ 的概率投出全局最大值 $n$，此时它必定获胜。
- 
- 有 $(k-1)/k$ 的概率投出 $1$ - $k-1$ 中的某个数字，此时点数不超过 $k-1$，而其余骰子上的数字均 大与等于 $k$，因此第一颗骰子必败，胜者必然出现在后 $k-1$ 颗骰子中。
- 
- 根据递归假设，后 $k-1$ 颗骰子在剩余数字上获胜概率相等，均为 $1/(k-1)$。因此它们各自的综合获胜概率为 $(k-1)/k × 1/(k-1) = 1/k$。
- 
- 递归边界 $k=2$ 可直接验证满足公平性。

故所有骰子的获胜概率均为 $1/k$，符合要求。

### 有解条件

该构造在每一步至少消耗 $k$ 个数字（第一颗骰子 $k$ 面），递归下去最小总面数为：
$f(k) = k + (k-1) + ... + 1 = k(k+1)/2$

因此当且仅当 $n \ge k(k+1)/2$ 时有解。若不满足，直接输出 NO。

## 复杂度

递归深度为 $O(k)$，每一层分配的数字总和为 $n$，总时间复杂度 $O(n)$，空间复杂度 $O(n)$。在 $k \le 500，n \le 10^6$ 的数据范围下可以高效通过。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<vector<int>> f(int k, int n, int o = 0) {
    vector<vector<int>> r;
    if (k == 1) {
        vector<int> v;
        for (int i = 1; i <= n; ++i) v.push_back(o + i);
        r.push_back(v);
        return r;
    }
    if (k == 2) {
        vector<int> v1 = {o + 1, o + n};
        vector<int> v2;
        for (int i = 2; i < n; ++i) v2.push_back(o + i);
        r.push_back(v1);
        r.push_back(v2);
        return r;
    }
    vector<int> v;
    for (int i = 1; i <= k - 1; ++i) v.push_back(o + i);
    v.push_back(o + n);
    r.push_back(v);
    vector<vector<int>> t = f(k - 1, n - k, o + k - 1);
    r.insert(r.end(), t.begin(), t.end());
    return r;
}

int main() {
    ios::sync_with_stdio(0); cin.tie(0);
    int k, n;
    cin >> k >> n;
    long long m = 1LL * k * (k + 1) / 2;
    if (n < m) {
        cout << "NO\n";
        return 0;
    }
    vector<vector<int>> d = f(k, n);
    for (const auto& v : d) {
        cout << v.size();
        for (int x : v) cout << ' ' << x;
        cout << '\n';
    }
    return 0;
}
```
