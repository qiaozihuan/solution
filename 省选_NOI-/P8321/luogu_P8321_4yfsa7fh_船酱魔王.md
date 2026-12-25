# P8321 『JROI-4』沈阳大街 2 题解

## 题意回顾

给定两个长度为 $ n $ 的序列 $ A,B $，对于长度为 $ n $ 的排列 $ \pi $，记 $ f(\pi) $ 为：

$$ f(\pi)=\prod_{i=1}^n\min\{A_i,B_{\pi_i}\} $$

你需要求出下式的值：

$$ (\frac{1}{n!}\sum_{\pi}{f(\pi)}) \bmod 998244353 $$

$ 1 \le n \le 5000 $，$ 1 \le A_i,B_i \le 10^9 $。

## 分析

题意转化为对于每个 $ A $ 匹配一个 $ B $，求出每对匹配的最小值并求积，要求出所有匹配方案的积的和乘上 $ n! $ 的逆元。

感觉给的那两个 $ A $ 的单调性和 $ A $ 与 $ B $ 最小值相对关系好像没啥用？

对于涉及到序列元素配对和大小关系的，我们考虑将所有元素放到一个大数组里，记为 $ c $，将 $ c $ 从大到小排序，第 $ i $ 个元素的所属序列记为 $ col_i $，数值记为 $ val_i $，这样我们从前往后考虑问题时只用考虑后面的那个值。

我们记录 $ cc_i $ 表示 $ \sum_{j=1}^{i-1}[col_j\ne col_i] $。

数据范围支持设计平方动态规划，第一维用来记录 $ c_i $ 在 $ c $ 中的位置 $ i $，第二维记录有多少对数已经被匹配。

首先我们考虑元素 $ c_i $ 暂时没被配对的情况，即前保持 $ i-1 $ 个元素时同样对配对的状态，需要用 $ dp_{i-1,j} $ 更新 $ dp_{i,j} $。

考虑 $ c_i $ 被配对的情况，显然之前还有 $ cc_i-j+1 $ 个可配对异色元素，都会造成 $ val_i $ 的贡献，贡献与 $ dp_{i-1,j-1} $ 合并需要乘法，元素个数作为选择数也需要乘上每种选择对应的权值得到权值和，故综合列出转移方程如下：

$$ dp_{i,j} = dp_{i-1,j}+dp_{i-1,j-1}\times (cc_i-j+1) \times val_i $$

平方暴力转移即可，注意最后乘上阶乘的逆元。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
using namespace std;
const int N = 5005;
const int mod = 998244353;
int n;
int a[N];
int b[N];
int ca[N * 2];
int cb[N * 2];
int cc[N * 2];
struct node {
    int cl;
    int vl;
} c[N * 2];
bool operator<(node p1, node p2) {
    if(p1.vl != p2.vl) {
        return p1.vl > p2.vl;
    }
    return p1.cl < p2.cl;
}
int f[N * 2][N];
int ksm(int x, int y) {
    int res = 1;
    int mul = x;
    while(y) {
        if(y & 1) {
            res = (long long)res * mul % mod;
        }
        mul = (long long)mul * mul % mod, y >>= 1;
    }
    return res;
}
int main() {
    scanf("%d", &n);
    for(int i = 1; i <= n; i++) scanf("%d", &a[i]);
    for(int i = 1; i <= n; i++) scanf("%d", &b[i]);
    for(int i = 1; i <= n; i++) {
        c[i * 2 - 1].vl = a[i];
        c[i * 2].vl = b[i];
        c[i * 2 - 1].cl = 1;
        c[i * 2].cl = 2;
    }
    sort(c + 1, c + 2 * n + 1);
    for(int i = 1; i <= 2 * n; i++) {
        ca[i] = ca[i - 1], cb[i] = cb[i - 1];
        if(c[i].cl == 1) ca[i]++, cc[i] = cb[i];
        else cb[i]++, cc[i] = ca[i];
    }
    f[0][0] = 1;
    for(int i = 1; i <= 2 * n; i++) {
        f[i][0] = 1;
        for(int j = 1; j <= i / 2; j++) f[i][j] = (f[i - 1][j] + (long long)f[i - 1][j - 1] * max(0, cc[i] - j + 1) % mod * c[i].vl % mod) % mod;
    }
    int frac = 1;
    for(int i = 1; i <= n; i++) frac = (long long)frac * i % mod;
    frac = ksm(frac, mod - 2);
    printf("%lld\n", (long long)frac * f[2 * n][n] % mod);
    return 0;
}

```
