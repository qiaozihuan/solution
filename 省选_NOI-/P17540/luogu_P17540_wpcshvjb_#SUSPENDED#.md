# T3发迹

题正常做非常难（至少上位绿到青），但数学方法会好不少，这里是数学方法

~~虽然赛时也没切出来~~



## 题意转化

对于序列 $a$，其权值定义为：最长的 $len$，使得存在 $L>1$ 满足
$$
a_1a_2\cdots a_{len}=a_La_{L+1}\cdots a_{L+len-1}.
$$
也就是前缀在非开头位置出现的最长长度。若不存在则权值为 $0$。

给定每种元素出现次数 $c_i$，求所有重排中，权值最小的重排数量。

---

## 关键观察

### 1. 权值为 $0$ 的条件

权值为 $0$ 当且仅当首元素类型在整个序列中只出现一次。因为长度 $1$ 的匹配条件就是存在 $L>1$ 使得 $a_L=a_1$。

因此，只要存在某个 $c_i=1$，就可以把该唯一元素放在首位，权值为 $0$，这是最小可能值。

设出现次数为 $1$ 的类型个数为 $cnt_1$，总排列数分母为
$$
D=\prod_{i=1}^k c_i!.
$$
则权值为 $0$ 的重排数量为
$$
cnt_1\cdot \frac{(n-1)!}{D}.
$$

### 2. 所有 $c_i\ge 2$ 且 $k\ge 2$ 时，最小权值为 $1$

若每种元素都至少出现两次，则无论首位放什么类型，该类型在别处一定还会出现，因此长度 $1$ 的匹配必然存在，权值至少为 $1$。

另一方面，可以把首元素类型 $x$ 的其余出现全部集中在序列末尾，并让第二个元素类型 $y\ne x$。这样除开头外，所有 $x$ 后面要么还是 $x$，要么没有元素，均不会形成 $x$ 后紧跟 $y$ 的长度 $2$ 匹配。因此最长匹配长度只有 $1$。

所以此时最小权值恒为 $1$。问题转化为：计数不存在长度 $2$ 匹配的重排数量。

### 3. 长度 $2$ 匹配的禁止模式

设首元素类型为 $x$，第二个元素类型为 $y$。长度 $2$ 匹配存在，当且仅当存在 $L>1$ 使得
$$
a_L=x,\qquad a_{L+1}=y.
$$
因此，权值为 $1$ 的重排等价于：固定开头 $x,y$ 后，剩余部分不能出现 $x$ 后紧跟 $y$ 的相邻模式（位置 $1$ 后面的 $y$ 是允许的例外）。

### 4. 固定 $x\ne y$ 的计数

设 $A=c_x,\ B=c_y$。固定首元素为 $x$，第二元素为 $y$ 后，剩余部分有：
- $A-1$ 个 $x$，
- $B-1$ 个 $y$，
- 其他类型 $c_z$ 个。

禁止 $x$ 后紧跟 $y$。使用容斥，将 $i$ 个 $xy$ 对捆绑成块，得到
$$
\sum_{i=0}^{\min(A-1,B-1)}(-1)^i
\frac{(n-2-i)!}{(A-1-i)!(B-1-i)!i!\prod_{z\ne x,y}c_z!}.
$$
利用
$$
\frac{1}{(A-1-i)!}= \frac{A!}{A\cdot (A-1-i)!}
$$
可化为
$$
\frac{1}{D}\sum_i (-1)^i (n-2-i)!
\cdot A\binom{A-1}{i}\cdot B\binom{B-1}{i}.
$$
其中 $D=\prod c_z!$。

对 $y\ne x$ 求和并交换顺序。定义
$$
S_i=\sum_x A\binom{A-1}{i},\qquad
Q_i=\sum_x \left(A\binom{A-1}{i}\right)^2.
$$
则所有 $x\ne y$ 的贡献为
$$
\frac{1}{D}\sum_i (-1)^i (n-2-i)!(S_i^2-Q_i).
$$

### 5. 固定 $y=x$ 的计数

此时开头为 $xx$。禁止除开头这一对以外的任何 $xx$ 相邻。

把剩余 $A-2$ 个 $x$ 放入 $n-A$ 个非 $x$ 元素形成的空隙中，且不能放在紧接开头 $xx$ 的第一个空隙。共有 $n-A$ 个可用空隙，选择 $A-2$ 个：
$$
\binom{n-A}{A-2}.
$$
非 $x$ 元素排列数为 $\dfrac{(n-A)!}{\prod_{z\ne x}c_z!}$，所以
$$
\text{count}(x,x)
=\frac{(n-A)!}{\prod_{z\ne x}c_z!}\binom{n-A}{A-2}
=\frac{A!(n-A)!\binom{n-A}{A-2}}{D}.
$$

---

## 最终公式

若存在 $c_i=1$：
$$
\text{ans}=cnt_1\cdot (n-1)!\cdot D^{-1}\pmod{998244353}.
$$

否则（所有 $c_i\ge 2$ 且 $k\ge 2$）：
$$
\text{ans}=D^{-1}\left(
\sum_{i\ge 0}(-1)^i (n-2-i)!(S_i^2-Q_i)
+\sum_x A!(n-A)!\binom{n-A}{A-2}
\right)\pmod{998244353},
$$
其中 $A=c_x$，且当 $A-2<0$ 或 $A-2>n-A$ 时对应项为 $0$。

---

## 算法流程

1. 若 $k=1$，直接输出 $1$。
2. 计算 $D=\prod c_i!\bmod MOD$。
3. 若存在 $c_i=1$，统计 $cnt_1$，答案为
   $$
   cnt_1\cdot (n-1)!\cdot D^{-1}\bmod MOD.
   $$
4. 否则所有 $c_i\ge 2$：
   - 设 $maxA=\max c_i$，开数组 $S[0..maxA-1]$，初始为 $0$。
   - 对每个 $A=c_x$，枚举 $i=0..A-1$，计算
     $$
     val=A\binom{A-1}{i}\bmod MOD,
     $$
     累加 $S_i\mathrel{+}=val$，同时累加
     $$
     ans2\mathrel{+}=(-1)^i(n-2-i)!\,val^2.
     $$
   - 计算
     $$
     ans1=\sum_{i=0}^{maxA-1}(-1)^i(n-2-i)!\,S_i^2.
     $$
   - 令 $term1=ans1-ans2\pmod MOD$。
   - 对每个 $A=c_x$，若 $A\ge 2$ 且 $A-2\le n-A$，累加
     $$
     term2\mathrel{+}=A!(n-A)!\binom{n-A}{A-2}.
     $$
   - 答案为
     $$
     (term1+term2)\cdot D^{-1}\bmod MOD.
     $$

总枚举次数为 $\sum A=n\le 10^7$，复杂度 $O(n)$

**随后直接按照上面步骤模拟即可，非常简单**

---

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

const int MOD = 998244353;
const int MAXN = 10000005;
const int MAXK = 200005;
const int MAXT = 5;

int fac[MAXN], invfac[MAXN];
int S[MAXN];
int c[MAXT][MAXK];
int klen[MAXT], nn[MAXT];

int modpow(int a, long long e) {
    long long res = 1, base = a;
    while (e) {
        if (e & 1) res = res * base % MOD;
        base = base * base % MOD;
        e >>= 1;
    }
    return res;
}

void init(int n) {
    fac[0] = 1;
    for (int i = 1; i <= n; i++) {
        fac[i] = 1LL * fac[i - 1] * i % MOD;
    }
    invfac[n] = modpow(fac[n], MOD - 2);
    for (int i = n; i >= 1; i--) {
        invfac[i - 1] = 1LL * invfac[i] * i % MOD;
    }
}

int C(int n, int k) {
    if (k < 0 || k > n) return 0;
    return 1LL * fac[n] * invfac[k] % MOD * invfac[n - k] % MOD;
}

void Caliburne() {
    int T;
    cin >> T;

    int max_n = 0;
    for (int tc = 0; tc < T; tc++) {
        cin >> klen[tc];
        int n = 0;
        for (int i = 0; i < klen[tc]; i++) {
            cin >> c[tc][i];
            n += c[tc][i];
        }
        nn[tc] = n;
        max_n = max(max_n, n);
    }

    init(max_n);

    for (int tc = 0; tc < T; tc++) {
        int k = klen[tc];
        int n = nn[tc];

        if (k == 1) {
            cout << 1 << '\n';
            continue;
        }

        long long D = 1;
        for (int i = 0; i < k; i++) {
            D = D * fac[c[tc][i]] % MOD;
        }
        int invD = modpow(D, MOD - 2);

        int cnt1 = 0;
        for (int i = 0; i < k; i++) {
            if (c[tc][i] == 1) cnt1++;
        }

        if (cnt1 > 0) {
            long long ans = 1LL * cnt1 * fac[n - 1] % MOD * invD % MOD;
            cout << ans << '\n';
            continue;
        }

        // 此时所有 c_i >= 2，最小权值为 1
        int maxA = 0;
        for (int i = 0; i < k; i++) {
            maxA = max(maxA, c[tc][i]);
        }

        for (int i = 0; i < maxA; i++) {
            S[i] = 0;
        }

        long long ans2 = 0;

        for (int idx = 0; idx < k; idx++) {
            int A = c[tc][idx];
            for (int i = 0; i < A; i++) {
                int comb = C(A - 1, i);
                int val = 1LL * A * comb % MOD;

                S[i] += val;
                if (S[i] >= MOD) S[i] -= MOD;

                // w_i = (-1)^i * (n-2-i)! * i!
                int w = 1LL * fac[n - 2 - i] * fac[i] % MOD;
                if (i & 1) w = (MOD - w) % MOD;

                ans2 = (ans2 + 1LL * w * val % MOD * val) % MOD;
            }
        }

        long long ans1 = 0;
        for (int i = 0; i < maxA; i++) {
            if (S[i] == 0) continue;

            int w = 1LL * fac[n - 2 - i] * fac[i] % MOD;
            if (i & 1) w = (MOD - w) % MOD;

            ans1 = (ans1 + 1LL * w * S[i] % MOD * S[i]) % MOD;
        }

        long long term1 = (ans1 - ans2) % MOD;
        if (term1 < 0) term1 += MOD;

        long long term2 = 0;
        for (int idx = 0; idx < k; idx++) {
            int A = c[tc][idx];
            if (A >= 2 && A - 2 <= n - A) {
                int comb = C(n - A, A - 2);
                long long contrib = 1LL * fac[A] * fac[n - A] % MOD * comb % MOD;
                term2 = (term2 + contrib) % MOD;
            }
        }

        long long ans = (term1 + term2) % MOD * invD % MOD;
        cout << ans << '\n';
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    Caliburne();

    return 0;
}
```

---

## 复杂度分析

- 预处理阶乘：$O(\max n)$。
- 每组数据：
  - 若存在 $c_i=1$：$O(k)$。
  - 否则枚举 $\sum c_i=n$ 次，并做 $O(k)$ 的额外计算。
- 总时间复杂度 $O(\max n+\sum n)$，空间复杂度 $O(\max n)$。

对于 $n\le 10^7$ 可以通过。

****

# 尾声&彩蛋

我的赛时排名（不许说我菜！）：

![](/file/88/7cAg6k_0XOuzDb7joIZ6_.png)
