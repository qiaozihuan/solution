## [P8850 Jalapeno and Garlic](https://www.luogu.com.cn/problem/P8850)

### 题意

每个位置有 $a_i$ 个棋子，除了指定位置之外其他位置的棋子都等概率向左或向右移动，问所有棋子到指定位置的期望。

### 分析

先假定选择的位置 $k = 0$。

设 $f_i$ 为第 $i$ 个点一个棋子到 $0$ 的期望步数，显然有 $f_0 = f_n = 0$。

由题意

$f_i = \frac{1}{2}f_{i - 1} + \frac{1}{2}f_{i + 1} + 1$

观察得

$f_1 = \frac{1}{2}f_2 + 1$

$f_2 = \frac{2}{3}f_3 + 2$    

$f_3 = \frac{3}{4}f_4 + 3$

则不难看出

$f_i = \frac{i}{i + 1}f_{i + 1} + i$

又

$f_{n - 1} = f_n + n - 1 = n - 1$

$f_{n - 2} = 2(n - 2)$

$f_{n - 3} = 3(n - 3)$

则不难看出

$f_i = i(n - i)$

则对于选取得点 $k$ 就有

$ans_k = \sum_{i = 1}^n f_{|k - i|}a_i$

展开得

$ans_k = -\sum_1^n a_i \times i^2 + a_k \times k^2 + (2  \times  i - n)\sum_1^i a_i \times i + (2  \times  i + n)\sum_{i + 1}^n a_i\times i + (i \times n - i ^2)\sum_1^i a_i - (i^2 + i \times n)\sum_{i + 1}^n a_i$

不难发现，只需要预处理 $a_i$，$a_i \times i$，$a \times i ^ 2$ 得前缀和就可以处理上式，则对于每个 $k$ 可以 $O(1)$ 求得，便可在求出后取最小获得答案。

及。

如果此题得数据变大那还应使用高深的 NTT，但是由于此题数据可以由 __int128 储存，故可以最后取模，这题得模数起到了诈骗得作用。

### 代码

```C++
    read(n);
    for (int i = 1; i <= n; i++) read(a[i]);
    for (int i = 1; i <= n; i++) pre[i][0] = pre[i - 1][0] + a[i];
    for (int i = 1; i <= n; i++) pre[i][1] = pre[i - 1][1] + a[i] * i;
    for (int i = 1; i <= n; i++) pre[i][2] = pre[i - 1][2] + a[i] * i * i; 
    for (__int128 i = 1; i <= n; i++) 
    {
        ans = min(ans, - pre[n][2] + (2 * i - n) * pre[i][1]
         + (i * n - i * i) * pre[i][0] + (2 * i + n) * (pre[n][1] - pre[i][1])
         - (i * i + i * n) * (pre[n][0] - pre[i][0]));
    }
    ans %= 1004535809;
    write(ans);
```
