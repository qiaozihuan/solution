## 题目分析

给定正整数 $a$，要求寻找三个正整数 $b, c, d \le 49999$，满足等式：

$$a+b+c+d=\gcd(a,b)+\operatorname{lcm}(c,d)$$

直接搜索 $b, c, d$ 的三维解空间显然是不可行的．为了使问题更易于处理，我们可以将等式移项，分离与 $a,b$ 和 $c,d$ 相关的部分：

$$a+b-\gcd(a,b) = \operatorname{lcm}(c,d)-c-d$$

令 $L(a,b) = a+b-\gcd(a,b)$ 和 $R(c,d) = \operatorname{lcm}(c,d)-c-d$．问题转化为，对于给定的 $a$，寻找 $b, c, d$ 使得 $L(a,b) = R(c,d)$．

## 核心思路：Meet-in-the-Middle

这个等式结构非常适合采用 Meet-in-the-Middle 的思想．我们可以：
1. **预处理**：生成一个由 $R(c,d)$ 的值构成的集合 $S$．
2. **查询**：对于每个给定的 $a$，遍历所有可能的 $b$，计算 $L(a,b)$ 的值，并检查该值是否存在于集合 $S$ 中．

然而，朴素的实现存在两个主要挑战：

1. **预处理效率**：遍历所有 $c,d \in [1, 49999]$ 来构建集合 $S$ 的复杂度约为 $\mathrm O(N^2 \log N)$（其中 $N=49999$），过高．
2. **查询效率**：对于每组数据，遍历所有 $b \in [1, 49999]$ 的复杂度约为 $\mathrm O(N \log a)$，在 $t$ 组数据下总查询复杂度为 $\mathrm O(t \cdot N \log a)$，同样无法接受．

因此，我们需要对预处理和查询两个阶段进行优化．

## 优化一：预处理

为了让 $R(c,d) = \operatorname{lcm}(c,d)-c-d$ 的值能够覆盖尽可能大的范围，我们需要让 $\operatorname{lcm}(c,d)$ 尽可能大．当 $c,d$ 互质时，$\operatorname{lcm}(c,d) = c \cdot d$，可以取到较大的值．

一个自然的想法是选择 $c,d$ 为两个不同的素数 $p_i, p_j$．此时 $R(p_i, p_j) = p_i p_j - p_i - p_j$．由于 $N=49999$ 以内的素数有 5133 个，遍历素数对的复杂度约为 $\mathrm O(\pi(N)^2)$，这是完全可以接受的．

### 奇偶性分析

这种构造方式存在一个缺陷．我们来分析 $L$ 和 $R$ 的奇偶性：
- **L**: $L(a,b) = a+b-\gcd(a,b)$．
  - 若 $b$ 为偶数，则 $a, b, \gcd(a,b)$ 的奇偶性与 $a$ 相同或均为偶数，最终 $L$ 的奇偶性与 $a$ 相同．
  - 若 $b$ 为奇数，当 $a$ 为偶数时，$\gcd(a,b)$ 为奇数，$L$ 为偶 $+$ 奇 $-$ 奇 $=$ 偶；当 $a$ 为奇数时，$\gcd(a,b)$ 为奇数，$L$ 为奇 $+$ 奇 $-$ 奇 $=$ 奇．
  - 综上，$L(a,b)$ 的奇偶性总是与 $a$ 的奇偶性相同．
- **R**: $R(p_i, p_j) = p_i p_j - p_i - p_j$．
  - 若 $p_i, p_j$ 均为大于 2 的素数（即奇数），则 $R$ 为 奇 $\times$ 奇 $-$ 奇 $-$ 奇 $=$ 奇．
  - 若其中一个素数为 2，例如 $p_i=2$，则 $R$ 为 $2p_j - 2 - p_j = p_j - 2$，其奇偶性与 $p_j$ 相反．

当 $a$ 是一个较大的偶数时，$L(a,b)$ 必为偶数．而我们用奇素数对生成的 $R$ 值均为奇数，这将导致无解．

为了解决这个问题，我们需要构造一批值域覆盖足够广的偶数 $R$．一个简单的构造方法是令 $c=2p_i, d=2p_j$，其中 $p_i, p_j$ 是不同的素数．此时 $\gcd(c,d) = 2\gcd(p_i, p_j) = 2$，$\operatorname{lcm}(c,d) = \frac{cd}{\gcd(c,d)} = 2p_i p_j$．

$$R(2p_i, 2p_j) = 2p_i p_j - 2p_i - 2p_j$$

这个值恒为偶数，且同样能够生成大量不同的值．

### 最终预处理方案

我们预处理两类 $R$ 值：

1. $p_i p_j - p_i - p_j$，其中 $p_i, p_j$ 是不同的素数．
2. $2p_i p_j - 2p_i - 2p_j$，其中 $p_i, p_j$ 是不同的素数．

这个构造出的集合 $S$ 密度非常高，足以在后续查询中找到解．

## 优化二：查询

尽管我们有了集合 $S$，但 $\mathrm O(t \cdot N \log a)$ 的查询复杂度依然是瓶颈．我们可以采用类似的思路剪枝．

选择素数作为 $b$ 的候选值是一个很好的启发式策略，原因如下：

1. **计算简化**：若 $b$ 是一个不整除 $a$ 的素数，则 $\gcd(a,b)=1$，$L$ 的计算简化为 $a+b-1$，避免了昂贵的 `gcd` 运算．
2. **覆盖率高**：素数在 $[1, N]$ 区间内分布足够多，有很大概率能通过素数 $b$ 找到解．

### 最终查询策略

1. 对于给定的 $a$，首先遍历所有 $b \in [1, 49999]$ 且 $b$ 为素数．计算 $L(a,b)$ 并检查其是否在集合 $S$ 中．如果找到解，则停止搜索．
2. 如果遍历完所有素数 $b$ 仍未找到解，再遍历所有合数 $b \in [1, 49999]$ 进行补充搜索．

实践证明，由于我们构造的集合 $S$ 密度极高，第一步（搜索素数 $b$）几乎总能找到解，而且出题人的数据里似乎没卡这个东西，使得单次查询的实际表现达不到最坏情况，从而通过本题．

## 实现细节

由于哈希表太慢了，需要使用更加快速的方式．$R$ 的值域大概在 $10^9$ 的数量级，使用 `std::bitset` 来存储集合 $S$ 是一个时空效率俱佳的选择．代码里用了一个首尾各遍历一轮 $c,d$ 的方式来避免大量的哈希表读写．

## 代码实现

```cpp
const int NN = 49999;
const int N = NN + 9;
const int M = 3e5 + 9;
bitset<int(2e9) + 9> bs1, bs2;
unordered_map<int, vector<int>> mp;

bool vis[N];
int pri[N], np, b[M], c[M], d[M];
inline void Init() {
  rep (i, 2, NN) {
    if (!vis[i]) pri[++np] = i;
    re (j, np) {
      if (1ll * i * pri[j] > NN) break;
      vis[i * pri[j]] = 1;
      if (i % pri[j] == 0) break;
    }
  }
}

signed main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  Init();
  re (i, np) {
    rep (j, i + 1, np) {
      ll res = 1ll * pri[i] * pri[j] - pri[i] - pri[j];
      if (res < 0) continue;
      if (res > ll(2e9)) break;
      bs1.set(res);
    }
  }
  re (i, np) {
    if (2ll * pri[i] > NN) break;
    rep (j, i + 1, np) {
      if (2ll * pri[j] > NN) break;
      ll res = 2ll * pri[i] * pri[j] - 2ll * pri[i] - 2ll * pri[j];
      if (res < 0) continue;
      if (res > ll(2e9)) break;
      bs1.set(res);
    }
  }
  int T;
  cin >> T;
  re (t, T) {
    ll x;
    cin >> x;
    bool ok = 0;
    re (ii, np) {
      int i = pri[ii];
      int g = 1;
      if (x % i == 0) g = i;
      ll tar = x + i - g;
      if (bs1.test(tar)) {
        b[t] = i;
        mp[tar].push_back(t);
        bs2.set(tar);
        ok = 1;
        break;
      }
    }
    if (ok) continue;
    re (i, NN) {
      ll tar = x + i - __gcd<ll>(x, i);
      if (bs1.test(tar)) {
        b[t] = i;
        mp[tar].push_back(t);
        ok = 1;
        bs2.set(tar);
        break;
      }
    }
    if (!ok) cout << "NO!" << x << '\n', exit(0);
  }
  re (i, np) {
    rep (j, i + 1, np) {
      ll res = 1ll * pri[i] * pri[j] - pri[i] - pri[j];
      if (res < 0) continue;
      if (res > ll(2e9)) break;
      if (bs2.test(res)) {
        for (auto id : mp[res]) c[id] = pri[i], d[id] = pri[j];
      }
    }
  }
  re (i, np) {
    if (2ll * pri[i] > NN) break;
    rep (j, i + 1, np) {
      if (2ll * pri[j] > NN) break;
      ll res = 2ll * pri[i] * pri[j] - 2ll * pri[i] - 2ll * pri[j];
      if (res < 0) continue;
      if (res > ll(2e9)) break;
      if (bs2.test(res)) {
        for (auto id : mp[res]) c[id] = 2ll * pri[i], d[id] = 2ll * pri[j];
      }
    }
  }
  re (i, T) cout << b[i] << ' ' << c[i] << ' ' << d[i] << '\n';
  return 0;
}
```
