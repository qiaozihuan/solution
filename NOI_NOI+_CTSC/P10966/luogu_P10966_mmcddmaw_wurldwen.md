**题解参考**

《挑战程序设计竞赛》p342-343

---

**题意简化**

给定一个长度为$n$的非严格单调递增数列$a_0, a_1,...,a_{n-1}$，每一次操作可以使数列中任何一项的值减$1$。现在要使数列中每一项都满足其他项中至少有$k-1$项和它相等。求至少要对这个数列进行多少次操作。

---

**问题分析**

由于 $a_0$ 是数列中最小的值，很显然没有必要把任何一个数减到 $a_0$ 以下，所以就有至少 $k-1$ 个其他的数需要减少至和 $a_0$ 相等。又因为减小大的值而保留小的值不会使结果更优，所以可以从小到大选择需要减少至 $a_0$ 的项。对于剩下的部分也有同样的结论成立。这样，我们就有了下面的 DP 方程。

---

**动态规划方程**

$dp_i$：只考虑前 $i$ 项的情况下，满足题目条件的最少操作次数。

$ dp_i = \min\left\{ dp_j + (a_{j+1} - a_j) + \dots + (a_{i-1} - a_j) \mid 0 \leq j \leq i-k \right\} $（将 $[j + 1, i - 1]$ 的$a$都减到$a_j$）

最终答案为 $dp_n$。

**注意**：$[0, k - 1]$的$a$操作完后全变为$a_0$, 区间内的$a$不能作为$a_j$被选取，所以$[k, 2k - 1]$的$i - k$ 无用

---

**优化与预处理**

直接计算的复杂度为 $O(n^3)$。不过转移方程中涉及到了部分和的计算，可以通过预处理出这些值对算法进行改进。

令 $S_i = a_0 + \dots + a_{i-1}$

$$
dp_i = \min\left\{ dp_j + S_i - S_j - a_j \times (i-j) \mid 0 \leq j \leq i-k \right\}
$$

这样复杂度就降为了 $O(n^2)$，不过由于题目中 $n$ 很大，仍然无法满足要求。由于只是按顺序进行转移是无法在规定时间内出解的，所以有必要挖掘转移方程中的一些特殊性质。

---

**线性函数优化**

对于某个 $i$，在 $j$ 从 $0$ 变化到 $i-k$ 的过程中 $S_i$ 是一个定值，因此先把它提到外面：

$$
dp_i = S_i + \min\left\{ dp_j - S_j - a_j \times (i-j) \mid 0 \leq j \leq i-k \right\}
$$

$\min$ 里面的项就是关于 $i$ 的线性函数：

$$
f_j(x) = -a_j \times x + dp_j - S_j + a_j \times j
$$

所以：

$$
dp_i = S_i + \min\left\{ f_j(i) \mid 0 \leq j \leq i-k \right\}
$$

也就是说，计算 $dp_i$ 就相当于从 $i-k+1$ 条直线中寻找 $x=i$ 的最小值。而 $dp_i$ 和 $dp_{i+1}$ 的区别仅在于 $dp_{i+1}$ 需要多考虑一条直线，并且所求的 $x$ 坐标增加了 $1$。

---

**特点分析**

- 使用某种数据结构维护所有可能成为最小值的直线的集合，并以成为最小值的顺序排列保存，记为 $L$。
- 计算 $dp_i$ 只需要取 $L$ 的头部的直线进行计算。
- $i$ 每增加 $1$，如果 $L$ 的头部的直线变得不是最小了，则删除之。
- 增加一条直线时对 $L$ 进行更新。
  
![](https://cdn.luogu.com.cn/upload/image_hosting/eattomwf.png)

如果使用二叉搜索树来维护 $L$，就可以得到一个 $O(n\log n)$ 的算法。更进一步，在本题中由于 $f_j$ 的斜率（$=-a_j$）具有非严格单调递减的性质，因而 $L$ 的更新可以从 $L$ 的末尾进行更新。这样，就可以使用双端队列代替二叉搜索树，从而更加高效地进行求解。

---

**双端队列优化**

- 使用双端队列维护所有可能成为最小值的直线的集合，并以成为最小值的顺序排列保存，记为 $L$。
- 计算 $dp_i$，只需要取 $L$ 的头部的直线进行计算。
- `i` 每增加 $1$，当 $L$ 的头部的直线变得不是最小时，则删除之。
- 增加一条直线时，先删除所有在 $L$ 的末尾中已经不可能成为最小值的直线，然后加入 $L$ 的末尾。

由于共对双端队列进行了最多 $n$ 次的加入和删除操作，因此这个算法的复杂度是 $O(n)$。

**注意**：

- 根据动态转移方程中提到的注意点，第一次添加的直线为$f_0(x)$， 之后需要等$i$更新到$2k$才能持续添加直线$f_{i - k}(x)$。
- 增加完当前的$f_{i - k}(x) $后还需要再次判断队首的直线是否过期，应该操作队尾再操作队首

---

**判定条件的推导**

假设有 3 条直线按照斜率排列有：

$$
f_1(x) = a_1 x + b_1 \\
f_2(x) = a_2 x + b_2 \\
f_3(x) = a_3 x + b_3
$$

其中 $a_1 \geq a_2 \geq a_3$

欲使得：

$$
a_2 x + b_2 \geq \min(a_1 x + b_1, a_3 x + b_3)
$$

即要求：

$$
a_2 x + b_2 - (a_1 x + b_1) \geq 0 
\text{或者} 
a_2 x + b_2 - (a_3 x + b_3) \geq 0
$$

即取 $a_2 x + b_2 < a_3 x + b_3$ 且 $a_2 x + b_2 < a_1 x + b_1$ 的补集。

解方程组：

$$
\begin{cases}
(a_2 - a_1)x < b_1 - b_2 \\
(a_3 - a_2)x > b_2 - b_3
\end{cases}
$$

$\Rightarrow$

$$
x < \frac{b_1 - b_2}{a_2 - a_1} ，
x > \frac{b_2 - b_3}{a_3 - a_2}
$$

$\Rightarrow$

$$
\frac{b_1 - b_2}{a_2 - a_1} > \frac{b_2 - b_3}{a_3 - a_2}
$$

取补集即：

$$
\frac{b_1 - b_2}{a_2 - a_1} \leq \frac{b_2 - b_3}{a_3 - a_2}
$$

故 $f_2$ 不可能成为最小值对应的直线 $\Leftrightarrow (a_2 - a_1)(b_3 - b_2) \geq (b_2 - b_1)(a_3 - a_2)$

---

**代码**

```
c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define f(j, x) (-a[j] * x + dp[j] - S[j] + a[j] * j)

void solve () {
    int n, k; cin >> n >> k;
    vector<int>a(n), S(n + 1), dp(n + 1);
    for (int i = 0; i < n; i++) cin >> a[i]; 
    for (int i = 0; i < n; i++) S[i + 1] = S[i] + a[i];

    auto check = [&](vector<int>&ji) -> bool {  //分析j[1]对应的f_j是不是不可能再成为最小值了
        vector<int>ai(3), bi(3);//f_j对应的系数，常数
        for (int i = 0; i < 3; i++) {
            ai[i] = -a[ji[i]];
            bi[i] = dp[ji[i]] - S[ji[i]] + a[ji[i]] * ji[i];
        }
        return ((ai[1] - ai[0]) * (bi[2] - bi[1]) >= (bi[1] - bi[0]) * (ai[2] - ai[1]));
    }; 

    deque<int>dq;//存dp[i]可选的j, [0, k - 1]的a[i]操作完后全变为a[0], 区间内的a[i]不能作为a[j]被选取，所以[k, 2k - 1]的i - k 无用, 不能存
    dq.push_back(0);

    for (int i = k; i <= n; i++) { //[0, k - 1]的a[i]肯定是转为a[0]
        while (dq.size() > 1) { //清理队尾
            int lst1 = dq.back(); dq.pop_back();
            int lst2 = dq.back();
            vector<int>temp = {lst2, lst1, i - k};//顺序要对应斜率依次减小
            if (!check(temp)) {
                dq.push_back(lst1);
                break;
            }
        }
        if (i >= 2 * k) dq.push_back(i - k); //增加直线

        while (dq.size() > 1) { //清理队首
            int fst = dq.front(); dq.pop_front();
            int scd = dq.front();
            if (f(fst, i) < f(scd, i)) { //不满足条件说明不该被清理
                dq.push_front(fst);
                break;
            }
        }
        dp[i] = S[i] + f(dq.front(), i);  //更新dp[i]
    }
    cout << dp[n] << endl;
}

signed main () {
    //freopen("in.txt", "r", stdin);
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);  //数据量较大，可能卡输入
    int t; cin >> t; while(t--) solve();
}
```
