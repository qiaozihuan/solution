接下来，我会顺着我的考场思路一步步推导。

过程是对考场思路的简化，我现场显然没这么顺，但也半小时写完了。

## 问题分析

记一个价值为 $v_i$，花费为 $c_i$ 的物品为 $(v_i, c_i)$.

首先题目要我们求的是“按性价比贪心能贪出最优”的方案数。那我们思考，按性价比贪心会有什么问题。

我们手玩或者瞪眼就可以发现，其实在较大的部分，按性价比贪心不会有问题，唯一的问题是当只剩 $2$ 块钱的时候，例如，有三个物品 $(4, 1)$, $(6, 2)$, $(1, 1)$。选 $(6, 2)$ 是更优的，但你因为 $(4, 1)$ 性价比更高而卡掉了 $(6, 2)$。

具体来说，如果到剩余 $2$ 块钱时，面前存在三个物品 $(a, 1)$, $(b, 2)$, $(c, 1)$，钦定 $a > c$，且 $a + c < b \le 2a$，那么就会吃亏，不满足要求。（注意，如果没有 $(c, 1)$，那么记作 $c = 0$，这很有用 ）

至此我们明确了一种不满足要求的情况。至于为啥只有这一种情况就够了，也就是充分性如何保证？我在现场没有仔细想，以下给出赛后的证明。

::::info[充分性证明]

## 总结选取的数的形态

观察性价比排序后的序列和选的数的序列，只写出 $c_i$，显然是：

- **[$1, 2$ 交错]**，**[几个 $1$]**，[几个 $2$]，**[一个 $1$]**，[$1, 2$ 交错]。
- 或者
- **[$1, 2$ 交错]**，**[几个 $1$]**，[几个 $2$]。

（整个序列是全部物品，加粗的是选的数）

这是容易证明的。不论怎么样，都可以写成这两种情况。而第二种又可以被 $(c = 0, 1)$ 统一为第一种，故不考虑。

## 试图证明

想要用一些不加粗的去替换加粗的，使答案更优。

**[$1, 2$ 交错]**，**[几个 $1$]**，[几个 $2$]，**[一个 $1$]**，[$1, 2$ 交错]。
   
由于你没选 [几个 2] 却选了 **[几个 1]**，说明你最后没钱了，要想替换，必须花费更少或相同。

- 显然用 $1$ 花费的物品去单独替换某个是不优的，因为所有未选的花费为 $1$ 的物品，即使花费这么低，按性价比排都排在最后，严格的不划算；

- 用 $2$ 花费的换 $2$ 花费的同理；

- 那如果用 $(a, 1)$ 和 $(c, 1)$ 去换一个 $(b, 2)$ 的物品，由顺序可知，$a, c \le \frac{b}{2}\Rightarrow a + c \le b$，因此不优。

- 只剩下用 $(b, 2)$ 替换 $(a, 1)$ 和 $(c, 1)$，显然要满足上述条件。

- 只可能用 $(b, 2)$ 换出一个或两个 $1$ 花费物品。如果补上一个 $(0, 1)$ 当作空物品，那就也符合上述条件。

**通过大量分类，结论得证。**
::::

既然不满足条件的更好求，我们不妨直接求不满足条件的数量，用总的 $2^n$ 减一下，得出最终答案。

## 算法构思

### 总结一下

现在问题变成了：如何找到合法的按性价比从高到低的选一些物品的方案，触发上述的不合法情况。

要尽量凑出 $a + c < b$，得要使 $b$ 尽量大，$a, c$ 尽量小。

显然得用恰当的枚举，把剩下问题转化成组合数。

### 找找灵感

观察“充分性证明”中对所买物品的分布的分析，发现对应到图上就是指：

- **[$1, 2$ 交错]**，**[几个 $1$ $(a, 1)$]**，[$(b, 1)$ 几个 $2$]，**[$(c, 1)$]**，[$1, 2$ 交错]。

注：$(b, 1)$ 在 [几个 $2$] 的最左端是因为要最大化 $b$。

### 理清枚举什么

由于 $(b, 1)$ 的位置始终在 [几个 $2$] 左端，是全选与不一定选的交界处。

- 因此考虑枚举 $(b, 1)$ 在原始序列中的位置。

- 接着，我们可以枚举 $(a, 1)$ 的位置。但是 $a$ 的取值是有要求的。为了保证可以优先选到 $(a, 1)$ 而不是 $(b, 2)$，要有 $a > \frac{b}{2}\Rightarrow 2a > b$，这个可以双指针做到线性。

- 确定了 $a$ 和 $b$ 以后，$c$ 要满足 $a + c < b\Rightarrow c < b - a$。于是 $c$ 的位置可以用第二个双指针线性维护。

大致框架是

```
// iB 是 b 的下标
// pA 是 a 取值的下界，对应到下标是右界
// pC 是 c 取值的上界 b - a，对应到下标是左界
for (int iB = 0; iB < n; iB++){
    while (pA < n and 2 * x[pA] > x[iB]) pA++;
    int pC = pA;
    for (int iA = pA - 1; iA > iB; iA--){
        while (pC < n and x[iA] + x[pC] >= x[iB]) pC++;
        /*一堆组合数*/
    }
}
```

### 算出组合什么

如此枚举是 $O(n^2)$ 的，那么里面的组合数就得给力了。

1. 先考虑左半边 **[$1, 2$ 交错]**，**[几个 $1$ $(a, 1)$]** 的取值

   我们得保证选取的物品满足“按性价比从高到低取”的条件，并且选取的物品价值之和是 $m$。

   除去 $(a, 1)$ 和 $(c, 1)$ 花费的 $2$ 块钱，我们要在 $(a, 1)$ 左边连续一段物品中选出 $m - 2$ 花费的物品。
   - 对于价值 $\in (b, +\infty)$ 的物品，必要么花费为 $2$，要么花费为 $1$，但都被选取。
   - 对于价值 $\in (a, b)$ 的物品，如果花费为 $2$，那么不被选取；如果花费为 $1$，那么选取。

   记 $part1$ 表示 $(b, +\infty)$ 中的物品数，$part2$ 为 $(a, b)$ 中的物品数。要在给 $part1$ 个数分别决定 $1$ 或 $2$，给 $part2$ 个数决定 $0$ 或 $1$，总和是 $m - 2$。那么不妨给 $part1$ 中所有数减去 $1$。也就是在 $part1 + part2$ 个数中选出 $m - 2 - part1$ 个 $1$。这就是：

   $$
   {part1 + part2 \choose m - 2 - part1}
   $$

2. 再考虑右半边 $c$ 的取值，显然在 $[0, b - a)$ 的任何一个值作 $c$ 就行了，记 $[0, b - a)$ 中物品数量为 $part3$，这实际上就是在 $part3$ 个物品中每个独立决定选还是不选，反正选了的物品中的最大值都在 $[0, b - a)$。（这里可以一个都不选，就相当于选了 $(c = 0, 1)$ ）。这就是：

   $$
   2^{part3}
   $$


然后组合数部分就能写了。

```
int part1 = iB, part2 = iA - iB - 1, part3 = n - pC;
int need = m - 2 - part1;
if (x[iA] >= x[iB]) break;
if (need >= 0 and need <= part1 + part2) ans += C[part1 + part2][need] * p2[part3];
```

## 最终代码

这是赛后敲的，赛时的 modint 显然就没这么好看了。

```
#include <bits/stdc++.h>
using namespace std;
typedef unsigned int uint;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef __int128 lll;
typedef __float128 lld;
typedef pair <int, int> pii;
typedef pair <ll, ll> pll;
const int MOD = 998244353;
#define len(x) ((int)x.size())
#define all(x) x.begin(), x.end()
#define rall(x) x.rbegin(), x.rend()

template <typename T> T qpow(T a, ll b = -1){
    T res = 1;
    while (b){
        if (b & 1) res *= a;
        a *= a, b >>= 1;
    }
    return res;
}
template <const int mod> int norm(int x){ return (x + (x < 0) * mod - (x >= mod) * mod); }
template <const int mod> struct modint{
    int x = 0;
    int val(){ return x; }
    modint() = default;
    modint(ll _x) : x(norm <mod> (int(_x % mod))){};
    modint& operator += (modint v){ x = norm <mod> (x + v.x); return *this; }
    friend modint operator - (modint u){ u.x = norm <mod> (-u.x); return u; }
    modint& operator -= (modint v){ x = norm <mod> (x - v.x); return *this; }
    modint& operator *= (modint v){ x = int(ll(x) * v.x % mod); return *this; }
    modint inv(){ return qpow(*this, mod - 2); }
    modint& operator /= (modint v){ return *this *= v.inv(); }
    friend modint operator + (modint u, modint v){ return u += v; }
    friend modint operator - (modint u, modint v){ return u -= v; }
    friend modint operator * (modint u, modint v){ return u *= v; }
    friend modint operator / (modint u, modint v){ return u /= v; }
    friend std::ostream& operator << (std::ostream& os, modint u){ return os << u.x; }
};
using Z = modint <MOD>;

Z C[5005][5005];
Z p2[5005] = {1};

int n, m;
int x[5005];

void solve(){
    cin >> n >> m;
    for (int i = 0; i < n; i++) cin >> x[i];
    sort(x, x + n);
    reverse(x, x + n);

    int pA = 0;
    Z ans = 0;
    for (int iB = 0; iB < n; iB++){
        while (pA < n and 2 * x[pA] > x[iB]) pA++;
        int pC = pA;
        for (int iA = pA - 1; iA > iB; iA--){
            while (pC < n and x[iA] + x[pC] >= x[iB]) pC++;
            int part1 = iB, part2 = iA - iB - 1, part3 = n - pC;
            int need = m - 2 - part1;
            if (x[iA] >= x[iB]) break;
            if (need >= 0 and need <= part1 + part2) ans += C[part1 + part2][need] * p2[part3];
        }
    }
    cout << p2[n] - ans << endl;
}

int main(){
    for (int i = 0; i <= 5000; i++){
        for (int j = 0; j <= i; j++){
            if (j == 0 or j == i) C[i][j] = 1;
            else C[i][j] = C[i - 1][j - 1] + C[i - 1][j];
        }
    }
    for (int i = 1; i <= 5000; i++) p2[i] = p2[i - 1] * 2;

    int c, T; cin >> c >> T;
    while (T--) solve();
    return 0;
}
```
