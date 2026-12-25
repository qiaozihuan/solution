# P14139 「SFMOI Round II」Strange Counting Game 题解

## 题目分析

本题要求计算以下和式：

$$
S = \sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor
$$

看上去一团乱麻，那我们不妨从暴力写起。

## 解题思路

### 1. 模拟（10 分）

很简单一个模拟计算，一步一步算下去就行了~~应该不需要讲解吧~~

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long mod=1e9+7;
long long solve(long long n){
    long long sum=0;
    for (long long x=1;x<=n;x++) {
        sum+=(x*x)/n;
        sum+=(long long)sqrt(n*x);
        sum%=mod;
    }
    return sum;
}
int main() {
    int T;
    cin>>T;
    while(T--){
        long long n;
        cin>>n;
        cout<<solve(n)<<"\n";
    }
    return 0;
}
```

### 2. 找规律

考场上不知道原式该怎么推导怎么办？我们不妨来算一算对于每个数 $n$ 求出来的 $S$ 是多少吧，说不定就看出规律了。 

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| :----------: | :----------: | :----------: | :----------: | :----------: | :----------: | :----------: |
| $S$ | $2$ | $5$ | $10$ | $18$ | $26$ | $37$ |

wow，不难发现这些 $S$ 都和 $n^2$ 很接近欸，但是为什么有的是 $+1$，有的是 $+2$ 呢？  

诶！注意到 $\sqrt{4} = 2$，那是不是如果 $n$ 是完全平方数，就要让 $S$ 加上一个 $\sqrt{n}$ 呢？我们接着算下去吧。 

容易算出，当 $n = 9$ 时，$S = 84$，这佐证了我们的想法，可是接着算下去，就会发现当 $n = 12$ 时，$S = 146$，这又是怎么回事？

注意到 $12 = 3 \times 4$，那么正确的规律应该就是：
$$
S = n^2 + b
$$
其中 $b$ 是 $n$ 的最大平方因子，即最大的整数 $b$ 使得 $b^2$ 能整除 $n$。

那么我们就可以先用这个规律写题啦，再用样例验证就行了。证明过程在最后。  

## 算法思路（正解）

1. **计算 $n^2 \bmod (10^9+7)$**
   - 直接计算 $n^2$ 会溢出，需要对于 $n$ 取模后计算。

2. **计算 $n$ 的最大平方因子 $b$**
   - 对 $n$ 进行质因数分解。
   - 对于每个质因子 $p$ 及其指数 $e$，将 $p^{\lfloor e/2 \rfloor}$ 乘入 $b$。
   - 处理完所有小质因子后，检查剩余部分是否为完全平方数。

3. **输出**
   - 结果为 $(n^2 + b) \bmod (10^9+7)$。

## 代码实现

大部分在上一部分我已经说过了，但这里有必要提一嘴：先用筛法求出 $10^6$ 内素数，以避免重复的计算。  

其次就是 $n$ 的范围实在太大了，所以我使用了二分法计算整数平方根以防止可能出现的浮点数精度问题。  

最后，想必你也看到了题目的提示，快读，`scanf`，或者去同步的 `cin` 都可以，不然会炸时间的。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAX = 1000000;  // 筛法处理的最大范围
const int MOD = 1000000007;  // 模数

vector<int> primes;  // 存储所有质数
bool is_prime[MAX + 1];  // 标记数组，记录是否为质数

// 埃式筛法，用于生成所有小于等于MAX的质数
void sieve() {
    // 初始化所有数为质数
    for (int i = 2; i <= MAX; i++) is_prime[i] = true;
    
    // 遍历所有数
    for (int i = 2; i <= MAX; i++) {
        // 如果i是质数
        if (is_prime[i]) {
            primes.push_back(i);  // 将i加入质数列表
            
            // 标记i的所有倍数为非质数
            for (int j = 2 * i; j <= MAX; j += i) {
                is_prime[j] = false;
            }
        }
    }
}

// 使用二分查找计算整数平方根
// 如果x是完全平方数，返回平方根；否则返回-1
ll integer_sqrt(ll x) {
    if (x == 0) return 0;  // 特殊情况处理
    
    ll low = 1, high = 1000000000;  // 二分查找范围，因为sqrt(1e18)≈1e9
    
    while (low <= high) {
        ll mid = low + (high - low) / 2;  // 防止溢出的中点计算
        ll square = mid * mid;  // 计算中点的平方
        
        if (square == x) return mid;  // 找到精确平方根
        else if (square < x) low = mid + 1;  // 平方根在右侧
        else high = mid - 1;  // 平方根在左侧
    }
    
    return -1;  // 不是完全平方数
}

int main() {
    sieve();  // 预处理质数表
    
    int T;  // 测试用例数量
    scanf("%d", &T);
    
    while (T--) {
        ll n;  // 输入的n
        scanf("%lld", &n);
        
        ll b = 1;  // 最大平方因子，初始化为1
        ll temp = n;  // n的临时副本，用于分解
        
        // 遍历所有预处理的质数
        for (int p : primes) {
            // 如果质数的平方大于剩余值，提前退出
            if (p * p > temp) break;
            
            // 如果p是temp的因子
            if (temp % p == 0) {
                int e = 0;  // 记录质因子p的指数
                
                // 计算质因子p的指数
                while (temp % p == 0) {
                    e++;
                    temp /= p;
                }
                
                // 计算p^(floor(e/2))，即最大平方因子中p的贡献
                ll factor = 1;
                for (int i = 0; i < e / 2; i++) {
                    factor *= p;
                }
                b *= factor;  // 乘入最大平方因子
            }
            
            // 如果已经分解完毕，提前退出
            if (temp == 1) break;
        }
        
        // 处理剩余的大质因子
        if (temp > 1) {
            ll root = integer_sqrt(temp);  // 检查剩余部分是否为完全平方数
            if (root != -1) {
                b *= root;  // 如果是完全平方数，将平方根乘入b
            }
        }
        
        // 计算答案
        ll n_mod = n % MOD;  // n对MOD取模
        ll ans = (n_mod * n_mod) % MOD; 
        ans = (ans + b) % MOD;  // 加上最大平方因子b
        
        printf("%lld\n", ans);
    }
    return 0;
}
```

## 证明过程

（赛后学习的 @[HHC883](luogu://user/1004349) 的过程 orz）  

### 证明步骤及详细推理

#### 步骤 1：原始求和式
$$
S = \sum_{x=1}^{n} \left( \left\lfloor \frac{x^2}{n} \right\rfloor + \left\lfloor \sqrt{nx} \right\rfloor \right)
$$
这是问题的原始定义，没有变化。

#### 步骤 2：分离求和
$$
S = \sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor
$$
将求和拆分为两个部分，便于单独处理每个取整函数。这是一个简单的线性拆分。~~不会看不懂吧~~

#### 步骤 3：重写第二个求和
$$
\sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor = \sum_{i=1}^{n} \sum_{x=1}^{n} [\sqrt{nx} \ge i]
$$
这里使用了取整函数的一个基本性质：对于任何实数 $y$，有 $\lfloor y \rfloor = \sum_{i=1}^{\infty} [y \ge i]$，其中 $[P]$ 是艾佛森括号（当命题 $P$ 为真时值为 1，否则为 0）。

由于 $\left\lfloor \sqrt{nx} \right\rfloor \leq n$（因为 $x \leq n$，所以 $\sqrt{nx} \leq \sqrt{n \cdot n} = n$），因此 $i$ 只需从 1 到 $n$。然后，交换求和顺序，先对 $i$ 求和，再对 $x$ 求和。

#### 步骤 4：简化不等式
$$
\sum_{i=1}^{n} \sum_{x=1}^{n} [\sqrt{nx} \ge i] = \sum_{i=1}^{n} \sum_{x=1}^{n} [nx \ge i^2]
$$

#### 步骤 5：解决关于 $x$ 的不等式
$$
\sum_{i=1}^{n} \sum_{x=1}^{n} [nx \ge i^2] = \sum_{i=1}^{n} \sum_{x=1}^{n} \left[x \ge \left\lceil \frac{i^2}{n} \right\rceil \right]
$$
不等式 $nx \ge i^2$ 等价于 $x \ge \frac{i^2}{n}$。由于 $x$ 是整数，这等价于 $x \ge \lceil \frac{i^2}{n} \rceil$。

#### 步骤 6：计算内层求和
$$
\sum_{i=1}^{n} \sum_{x=1}^{n} \left[x \ge \left\lceil \frac{i^2}{n} \right\rceil \right] = \sum_{i=1}^{n} \left( n - \left\lceil \frac{i^2}{n} \right\rceil + 1 \right)
$$
对于固定的 $i$，满足 $x \ge \lceil \frac{i^2}{n} \rceil$ 的 $x$ 的个数是 $n - \lceil \frac{i^2}{n} \rceil + 1$，但是为什么呢？

因为 $x$ 从 $1$ 到 $n$，且 $\lceil \frac{i^2}{n} \rceil \leq n$ 始终成立。这里，将求和索引 $i$ 替换为 $x$，得到：
$$
\sum_{x=1}^{n} \left\lfloor \sqrt{nx} \right\rfloor = \sum_{x=1}^{n} \left( n - \left\lceil \frac{x^2}{n} \right\rceil + 1 \right)
$$

#### 步骤 7：合并求和
$$
S = \sum_{x=1}^{n} \left\lfloor \frac{x^2}{n} \right\rfloor + \sum_{x=1}^{n} \left( n - \left\lceil \frac{x^2}{n} \right\rceil + 1 \right) = \sum_{x=1}^{n} \left( \left\lfloor \frac{x^2}{n} \right\rfloor + n - \left\lceil \frac{x^2}{n} \right\rceil + 1 \right)
$$
将两个求和合并为一个求和。简化括号内表达式：
$$
= \sum_{x=1}^{n} \left( n + 1 + \left\lfloor \frac{x^2}{n} \right\rfloor - \left\lceil \frac{x^2}{n} \right\rceil \right)
$$

#### 步骤 8：处理取整差
这里，$\sum_{x=1}^{n} (n + 1) = n(n+1)$，而 $\left\lfloor \frac{x^2}{n} \right\rfloor - \left\lceil \frac{x^2}{n} \right\rceil = - \left( \left\lceil \frac{x^2}{n} \right\rceil - \left\lfloor \frac{x^2}{n} \right\rfloor \right)$，所以：
$$
S = n(n+1) - \sum_{x=1}^{n} \left( \left\lceil \frac{x^2}{n} \right\rceil - \left\lfloor \frac{x^2}{n} \right\rfloor \right)
$$
现在，考虑 $\left\lceil \frac{x^2}{n} \right\rceil - \left\lfloor \frac{x^2}{n} \right\rfloor$。对于任何实数 $y$，有 $\lceil y \rceil - \lfloor y \rfloor = 0$ 如果 $y$ 是整数，否则为 1。因此，$\left\lceil \frac{x^2}{n} \right\rceil - \left\lfloor \frac{x^2}{n} \right\rfloor = 1$ 当且仅当 $\frac{x^2}{n}$ 不是整数，即 $x^2 \not\equiv 0 \pmod{n}$。所以：
$$
\left\lceil \frac{x^2}{n} \right\rceil - \left\lfloor \frac{x^2}{n} \right\rfloor = [x^2 \not\equiv 0 \pmod{n}]
$$
代回原式，可得：
$$
S = n(n+1) - \sum_{x=1}^{n} [x^2 \not\equiv 0 \pmod{n}]
$$

#### 步骤 9：简化指示函数求和
$$
= n^2 + \sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}]
$$
因为 $\sum_{x=1}^{n} [x^2 \not\equiv 0 \pmod{n}] = n - \sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}]$，代入得：
$$
S = n(n+1) - \left( n - \sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}] \right) 
$$ 
$$
= n^2 + n - n + \sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}] $$ 
$$
= n^2 + \sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}]
$$

#### 步骤 10：最大平方因子 $b$

我们有恒等式：
$$
\sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}] = b
$$
其中 $b$ 是最大的整数满足 $b^2 \mid n$。

证明：
1. 设 $n = b^2 \cdot m$，其中 $m$ 无平方因子。
2. $x^2 \equiv 0 \pmod{n}$ 当且仅当 $x^2 \equiv 0 \pmod{b^2 m}$。
3. $b \mid x$，设 $x = b \cdot k$，则 $(b k)^2 = b^2 k^2 \equiv 0 \pmod{b^2 m}$，即 $k^2 \equiv 0 \pmod{m}$。
4. 由于 $m$ 无平方因子，$k^2 \equiv 0 \pmod{m}$ 当且仅当 $k \equiv 0 \pmod{m}$。
5. 因此 $x = b \cdot k$ 且 $k \equiv 0 \pmod{m}$，即 $x$ 是 $b m$ 的倍数。满足条件的 $x$ 为 $b m, 2 b m, \dots, k b m$，其中 $k b m \leq n$，即 $k \leq \frac{n}{b m}$。
6. 由于 $n = b^2 m$，有 $\frac{n}{b m} = b$，所以上述 $k$ 最大取到 $b$，满足条件的 $x$ 共有 $b$ 个。

因此，$\sum_{x=1}^{n} [x^2 \equiv 0 \pmod{n}] = b$。

最终：
$$
S = n^2 + b
$$

注：以上证明过程主要参考了 @[HHC883](luogu://user/1004349)，主要步骤我思考，由我的朋友及 ds 补充过程，如有错误，欢迎指正！

谢鸣：感谢 @[MarsCheng](luogu://user/1119066) 神犇对我的证明过程及格式的修改！orz。

## 完结撒花！
