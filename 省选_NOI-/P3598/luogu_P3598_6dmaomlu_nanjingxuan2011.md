# 题目分析
题目要求计算 $N$ 个等比数列和的最小公倍数 $\operatorname{lcm}$。  
给定 $x$ 和 $a_1, a_2, \dots, a_N$，求：
$$
\operatorname{lcm}\left(\sum_{i=0}^{a_1} x^i,\; \sum_{i=0}^{a_2} x^i,\; \dots,\; \sum_{i=0}^{a_N} x^i\right) \bmod (10^9+7)
$$

# 数学推导

## 1. 等比数列求和转化
利用等比数列求和公式：
$$
f(a_t)=\sum_{i=0}^{a_t} x^i = \frac{x^{a_t+1}-1}{x-1}.
$$
根据最小公倍数的性质 $\operatorname{lcm}\!\left(\frac{A}{k},\frac{B}{k}\right)=\frac{\operatorname{lcm}(A,B)}{k}$，可将分母 $(x-1)$ 提取出来。  
令 $b_t = a_t + 1$，原问题转化为：
$$
\text{答案} = \frac{\operatorname{lcm}\!\left(x^{b_1}-1,\; x^{b_2}-1,\; \dots,\; x^{b_N}-1\right)}{x-1}.
$$

## 2. 关键数论性质
需要计算形如 $x^n-1$ 的数的 $\operatorname{lcm}$，用以下两个性质：

- **性质一（GCD 转化）**  
  $$
  \gcd(x^n-1,\; x^m-1) = x^{\gcd(n,m)}-1.
  $$
  可通过辗转相除法证明。

- **性质二（LCM 与 GCD 的分配律）**  
  $$
  \gcd\bigl(\operatorname{lcm}(A,B),\; C\bigr) = \operatorname{lcm}\bigl(\gcd(A,C),\; \gcd(B,C)\bigr).
  $$
  通过分析质因子指数（Min-Max 关系）可证。

## 3. 递推公式推导
利用 $\operatorname{lcm}(A,B)=\dfrac{A\cdot B}{\gcd(A,B)}$，可以将 $N$ 个数的 LCM 递推计算。

设 $L_n = \operatorname{lcm}(A_1, A_2, \dots, A_n)$，则：
$$
L_n = \frac{L_{n-1}\cdot A_n}{\gcd(L_{n-1}, A_n)}.
$$
将 $L_{n-1}$ 展开并应用性质二：
$$
\gcd(L_{n-1}, A_n) = \operatorname{lcm}\bigl(\gcd(A_1,A_n),\;\gcd(A_2,A_n),\;\dots,\;\gcd(A_{n-1},A_n)\bigr).
$$
再结合性质一：
$$
\gcd(A_i, A_n) = \gcd(x^{b_i}-1,\; x^{b_n}-1) = x^{\gcd(b_i,b_n)}-1.
$$
因此得到递归结构：
$$
\operatorname{lcm}(x^{b_1}-1,\dots,x^{b_n}-1) = 
\frac{\operatorname{lcm}(x^{b_1}-1,\dots,x^{b_{n-1}}-1)\cdot (x^{b_n}-1)}
{\operatorname{lcm}\!\bigl(x^{\gcd(b_1,b_n)}-1,\;\dots,\;x^{\gcd(b_{n-1},b_n)}-1\bigr)}.
$$

# 算法设计
根据递推公式设计记忆化搜索算法：

1. **状态定义**  
   `solve(S)` 表示计算集合 $S=\{b_1,b_2,\dots,b_k\}$ 对应的 $\operatorname{lcm}(x^{b_1}-1,\dots,x^{b_k}-1)$。

2. **状态转移**  
   - 取出集合中最大的元素 $b_{\text{last}}$（也可任意取一个）。  
   - 剩余集合 $S' = S \setminus \{b_{\text{last}}\}$。  
   - **分子**：`solve(S') * (x^b_last - 1)`。  
   - **分母**：构造新集合 $S_{\gcd} = \{\gcd(b, b_{\text{last}}) \mid b \in S'\}$，计算 `solve(S_gcd)`。  
   - 结果为分子除以分母（模意义下乘逆元）。

3. **边界条件**  
   - 空集返回 $1$。  
   - 单个元素返回 $x^{b}-1$。

4. **记忆化**  
   用 `map<vector<int>, int>` 存储已计算过的集合结果，注意对集合排序去重以保证状态唯一。

# AC 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
constexpr int mod = 1e9 + 7;
int x;
int n;

inline int qpow(int a, int b, int p) {
    int ret = 1;
    while (b) {
        if (b & 1) ret = ret * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return ret;
}

map<vector<int>, int> mp;

int solve(vector<int> &a) {
    sort(a.begin(), a.end());
    a.erase(unique(a.begin(), a.end()), a.end());
    if (a.empty()) return 1;
    if (a.size() == 1) return (qpow(x, a[0], mod) - 1 + mod) % mod;
    if (mp.count(a)) return mp[a];

    vector<int> b = a;
    b.pop_back();
    int pre = solve(b);                     // lcm(前 n-1 项)

    b.clear();
    for (size_t i = 0; i < a.size() - 1; ++i)
        b.push_back(__gcd(a[i], a.back()));
    int res = solve(b);                     // lcm(gcd(...))

    int last_term = (qpow(x, a.back(), mod) - 1 + mod) % mod;
    int ans = pre * last_term % mod * qpow(res, mod - 2, mod) % mod;
    return mp[a] = ans;
}

vector<int> a;

signed main() {
    scanf("%lld%d", &x, &n);
    x %= mod;
    for (int i = 1, t; i <= n; ++i) {
        scanf("%d", &t);
        a.push_back(t + 1);                 // b_i = a_i + 1
    }
    int numerator = solve(a);
    int denominator_inv = qpow(x - 1, mod - 2, mod);
    int final_ans = numerator * denominator_inv % mod;
    printf("%lld\n", (final_ans + mod) % mod);
    return 0;
}
