~~做了 1000 年~~

---

## 题意

对每个对象的比较操作有不同的花费，需要寻找比较顺序，使得花费最大的数的代价最小。

这相当于指定二叉树中序遍历序列，每个点有权值，构造一棵二叉树使得叶节点到根的最大权值路径权值最小。

## 常规做法

如果 `n` 的规模较小，可以用区间 DP 解决：\
设 `f[l][r]` 表示区间 `[l, r]` 的解，枚举中间点转移可 $O(n^3)$ 求解。

但是对于这题 `n` 最大可达到 $10^6$，显然会超时。

## 本题做法

注意到本题每个点比较的代价非常小，总的代价也不会超过 $\log (10^6) \times 9 \approx 180$，可以考虑用特殊手段优化。

我们**把原 DP 做法中的状态和 DP 值倒过来**，定义：

- `left[val][pos]` 表示使用**不超过** `val` 的代价查找区间，区间右端点为 `pos` 时最长合法区间的左端点。
- `right[val][pos]` 表示使用**不超过** `val` 的代价查找区间，区间左端点为 `pos` 时最长合法区间的右端点。

这样原来“求解区间最优”的问题就被转化为了“寻找覆盖 `[1, n]` 的 DP 值最小的合法区间”。

从小到大递推 `left[val][]` 和 `right[val][]`，对于每个代价 `val`，我们枚举中间点 `mid`，尝试借 `mid` 把两个代价不超过 `val - cost[mid]` 的最长区间 `[l, mid - 1]` 和 `[mid + 1, r]` 连接起来，形成一个更长的区间：

```cpp
int l = left[val - cost[mid]][mid - 1];
int r = right[val - cost[mid]][mid + 1];
left[val][r] = min(left[val][r], l);
right[val][l] = max(right[val][l], r);
```

正因为转移时需要“不超过”`val - cost[mid]` 的区间，我们状态定义也是“不超过”`val` 的区间的左右端点，这需要我们每次继承 `val - 1` 的状态：

```cpp
for (int i = 0; i < n; i++) {
    left[val][i] = left[val - 1][i];
    right[val][i] = right[val - 1][i];
}
```

同时，如果从 `pos` 花费不超过 `val` 的代价右端点最远能到 `right[val][pos]`，那么任何 `pos` 右侧的点一定也能到达，我们需要添加这个转移（实现见完整代码，左端点同理）。

通过这三个转移，我们能够求出给定 DP 值的最大覆盖，当 `right[val][1] == n` 时，存在解为 `val` 的合法区间，就是答案。

> 如果觉得这种优化过于抽象，可以想象状态空间是一个 $n \times n \times 180$ 的长方体，$x, y$ 轴表示左右端点位置，$z$ 轴表示对应的解。常规做法是在底面的平面上做 DP，通过更改逻辑，我们在侧面上进行 DP 并逐层向上，从而把规模为 $n^2$ 的状态缩小到了 $180n$。
>
> （如果觉得更抽象了就请忽略这段话）

## 实现

具体实现时可以使用滚动数组，最多只需要用到 `[val - 9, val - 1]`，所以 `val` 所在的一维开到 `10` 的大小即可。

*（注：代码区间为左闭右开，与上述文字描述略有不同）*

:::success[代码]
```cpp
#include <bits/stdc++.h>
const int N = 1e6 + 5;
using namespace std;
inline void Min(int &a, int b) { a = min(a, b); }
inline void Max(int &a, int b) { a = max(a, b); }

int n, T;
string str;
int ll[10][N], rr[10][N];
// ll[i][j]：费用不超过 i，能成功查找的区间 [x, j) 的最小 x
// rr[i][j]：费用不超过 i，能成功查找的区间 [j, x) 的最大 x

inline void solve(int test) {
    cin >> str;
    n = str.size();
    
    for (int i = 0; i <= n; i++) ll[0][i] = i, rr[0][i] = i;
        
    for (int i = 1, lst, now; i <= 180; i++) {
        lst = (i - 1) % 10, now = i % 10;
        
        for (int j = 0; j <= n; j++) {
            ll[now][j] = ll[lst][j];
            rr[now][j] = rr[lst][j];
        }
        
        for (int j = 0, pre, l, r; j < n; j++) {
            pre = (i - (str[j] - '0')) % 10;
            if (pre < 0) continue;
            l = ll[pre][j], r = rr[pre][j + 1];
            Min(ll[now][r], l), Max(rr[now][l], r);
        }
        
        for (int j = 0; j < n; j++) Max(rr[now][j + 1], rr[now][j]);
        for (int j = n; j > 0; j--) Min(ll[now][j - 1], ll[now][j]);
        
        if (rr[now][0] == n) {
            cout << "Case #" << test << ": " << i << "\n";
            return;
        }
    }
}

int main() {
    cin.tie(0)->sync_with_stdio(0);
    cin >> T;
    for (int i = 1; i <= T; i++) solve(i);
    return 0;
}
```
:::
