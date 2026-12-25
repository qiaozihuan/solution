该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定长串和短串，长度分别是 $n,m$。每项是方向与步数确定的指令，或通配符 `?`。一对指令相同或其中有通配符时便能匹配，求长串中有多少个长度为 $m$ 的区间能与短串逐项匹配。

# 思路

要同时检查所有起点，可以为重叠的每对指令计算一个分数。希望匹配的两项给出零，失配的两项给出正数。这样只要一个区间的总分为零，便知道其中每一对指令都匹配。

把通配符记作 $0$，把 $28$ 种已知指令分别记作 $1$ 到 $28$。对于一对编码 $x,y$，用 $xy(x-y)^2$ 计分。只要至少有一项是通配符，$xy$ 就会让得分归零。若两项都已知，则 $xy$ 为正，得分恰在 $x=y$ 时为零。

把长串记作 $a$、短串记作 $b$，下标均从 $0$ 开始。把短串叠到长串的起点 $s$ 后，第 $j$ 项对应 $x=a_{s+j}$ 和 $y=b_j$。将得分展开成 $x^3y-2x^2y^2+xy^3$，每一项就成了只依赖长串位置和只依赖短串位置的两个因子的乘积。以 $x^3y$ 为例，将序列 $(a_i^3)$ 与倒序的 $(b_j)$ 卷积。在卷积的第 $s+m-1$ 项，留下的下标恰好满足 $i+(m-1-j)=s+m-1$，也就是 $i=s+j$。该项正好累加起点 $s$ 对应的所有 $a_{s+j}^3 b_j$。另两项同样处理，仍在下标 $s+m-1$ 处取值。

每对指令的得分至多 $28^4$，区间总分至多 $m\cdot28^4$。在单个模数下，正总分也可能余零，因此分别模 $998244353$ 和 $1004535809$ 做 NTT。这是两个不同的质数，乘积大于总分上界。若两个余数都为零，总分就是两者乘积的倍数，在值域内只能取零。

两个模数都以 $3$ 为原根。变换长度 $N$ 取能容纳乘积全部 $n+m-1$ 项的最小二次幂。这里 $N\le 2^{20}$，能整除两个模数减一。对每个模数，先分别变换各项的两个序列，将变换后的数组逐点相乘，再把三个乘积按系数 $1,-2,1$ 合并。这与分别逆变换再相加等价，只需统一做一次逆变换。最后统计在两个模数下均得零分的起点。

# 复杂度分析

设 $N$ 为不小于 $n+m-1$ 的最小二次幂。计算两次常数个 NTT，时间复杂度为 $O(N\log N)$，空间复杂度为 $O(N)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

template<int mod>
int power(int x, int k) {
    int ans = 1;
    for (; k != 0; k >>= 1) {
        if (k & 1) ans = 1LL * ans * x % mod;
        x = 1LL * x * x % mod;
    }
    return ans;
}

template<int mod>
class NTT {
    int n;
    vector<int> rev, root;

public:
    explicit NTT(int n) : n(n), rev(n), root(n) {
        for (int i = 1; i < n; ++i) {
            rev[i] = (rev[i >> 1] >> 1) | ((i & 1) * (n >> 1));
        }
        for (int len = 1; len < n; len <<= 1) {
            int w = power<mod>(3, (mod - 1) / (2 * len));
            root[len] = 1;
            for (int j = 1; j < len; ++j) {
                root[len + j] = 1LL * root[len + j - 1] * w % mod;
            }
        }
    }

    void transform(vector<int> &f) const {
        for (int i = 0; i < n; ++i) {
            if (i < rev[i]) swap(f[i], f[rev[i]]);
        }
        for (int len = 1; len < n; len <<= 1) {
            for (int i = 0; i < n; i += 2 * len) {
                for (int j = 0; j < len; ++j) {
                    int u = f[i + j];
                    int v = 1LL * f[i + j + len] * root[len + j] % mod;
                    int sum = u + v;
                    int dif = u - v;
                    f[i + j] = sum >= mod ? sum - mod : sum;
                    f[i + j + len] = dif < 0 ? dif + mod : dif;
                }
            }
        }
    }

    void inverse(vector<int> &f) const {
        // 将下标 k 换成 -k，相当于改用逆单位根。
        reverse(f.begin() + 1, f.end());
        transform(f);
        int inv = power<mod>(n, mod - 2);
        for (int &x : f) x = 1LL * x * inv % mod;
    }
};

int encode() {
    char dir;
    cin >> dir;
    if (dir == '?') return 0;
    int step;
    cin >> step;
    const string dirs = "nsew";
    return 7 * static_cast<int>(dirs.find(dir)) + step;
}

int smallPower(int x, int k) {
    if (k == 1) return x;
    if (k == 2) return x * x;
    return x * x * x;
}

template<int mod>
void check(const vector<int> &a, const vector<int> &b, vector<bool> &ok) {
    int n = a.size(), m = b.size();
    int lim = 1;
    while (lim < n + m - 1) lim <<= 1;
    NTT<mod> ntt(lim);
    vector<int> f(lim), g(lim), h(lim);
    for (int k = 1; k <= 3; ++k) {
        fill(f.begin() + n, f.end(), 0);
        fill(g.begin() + m, g.end(), 0);
        for (int i = 0; i < n; ++i) f[i] = smallPower(a[i], k);
        for (int j = 0; j < m; ++j) g[m - 1 - j] = smallPower(b[j], 4 - k);
        ntt.transform(f);
        ntt.transform(g);

        // 先累加频域中的三个乘积，最后统一做逆变换。
        int coef = k == 2 ? -2 : 1;
        for (int i = 0; i < lim; ++i) {
            int prod = 1LL * f[i] * g[i] % mod;
            int value = (h[i] + 1LL * coef * prod) % mod;
            h[i] = value < 0 ? value + mod : value;
        }
    }
    ntt.inverse(h);
    for (int s = 0; s <= n - m; ++s) {
        if (h[s + m - 1] != 0) ok[s] = false;
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<int> a(n), b(m);
    for (int &x : a) x = encode();
    for (int &x : b) x = encode();

    vector<bool> ok(n - m + 1, true);
    check<998244353>(a, b, ok);
    check<1004535809>(a, b, ok);
    cout << count(ok.begin(), ok.end(), true) << '\n';
    return 0;
}
```
