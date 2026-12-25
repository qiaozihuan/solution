难题。给出一个详细一点的题解，会讲的非常慢。

---

观察每个人的决策，他们都会根据已知信息选择开锁概率最高的组合：

- 第一个人：由于没有任何已知信息，所以只能随便选一个钥匙 $p$ 一个锁 $q$ 开（$L(L+K)$ 种可能，成功概率为 $\frac{1}{L+K}$，因为任意一个锁在 $L+K$ 个钥匙里面有且仅有一个能配对）。

- 第二个人：若第一个人失败，则得到信息：$(p, q)$ 不可行。对于钥匙 $p$，其能配对的锁少了一种可能，对于锁 $q$，其能配对的钥匙也少了一种可能。所以 $p$ 与其他锁配对（$p$ 必须为真钥匙才能成功，概率 $\frac{L-1}{L+K-1} \times \frac{1}{L-1}=\frac{1}{L+K-1}$）、$q$ 与其他钥匙配对（概率 $\frac{1}{L+K-1}$）都是目前概率最高的决策。第二个人只会用 $p$ 与其他锁配对，或者用 $q$ 与其他钥匙配对。由于剩下的 $L-1$ 个锁和 $L+K-1$ 个钥匙都代表一个决策，所以第二人共有 $2L+K-2$ 种决策可能，并在这些可能中等概率选择。

- 第三个人：若第二个人选择用钥匙 $p$ 配对其他锁并失败，$p$ 已经确定了有两个不能开的锁，所以 $p$ 的信息最多，第三个人也会固定钥匙 $p$，配对更多的锁。相似地，若第二个人选择用锁 $q$ 配对其他钥匙并失败，第三人会固定锁 $q$，配对更多的钥匙。

- 后面的人和第三个人都一样，若前一个人失败，会跟着固定钥匙 $p$ 或锁 $q$（取决于第二个人）继续尝试，直到配对成功，或者发现固定的钥匙 $p$ 为假钥匙为止。

若配对成功，问题转化为 $(L-1, K)$。若固定了钥匙，并发现它是假钥匙，问题转化为 $(L, K-1)$。

把所有可能表示出来：

- 第一个人成功打开锁，概率为 $P(A)=\frac{1}{L+K}$，之后问题变为 $(L-1,K)$。

- 第一个人没有打开锁，但选择的是一把真钥匙，概率为 $P(\text{Real})=\frac{L-1}{L+K}$。此时第二个人有两种最优选择：
  - 固定这把钥匙，继续尝试其他锁，条件概率为 $P(K\mid \text{Real})=\frac{L-1}{2L+K-2}$，最后某人会找到正确的锁，问题变为 $(L-1,K)$。
  - 固定这把锁，继续尝试其他钥匙，条件概率为 $P(L\mid \text{Real})=\frac{L+K-1}{2L+K-2}$，最后某人会找到正确的钥匙，问题变为 $(L-1,K)$。

- 第一个人没有打开锁，且选择的是一把假钥匙，概率为 $P(\text{Fake})=\frac{K}{L+K}$。此时第二个人同样有两种最优选择：
  - 固定这把钥匙，继续尝试其他锁，条件概率为 $P(K\mid \text{Fake})=\frac{L-1}{2L+K-2}$，尝试完所有锁后会发现它是假钥匙，问题变为 $(L,K-1)$。
  - 固定这把锁，继续尝试其他钥匙，条件概率为 $P(L\mid \text{Fake})=\frac{L+K-1}{2L+K-2}$，最后某人会找到正确的钥匙，问题变为 $(L-1,K)$。

问题进入到更小的子问题，就能考虑 DP 了。

---

DP：设 $f_{i,j,c}$ 为共有 $i$ 个锁和真钥匙，$j$ 个假钥匙，开完所有锁后，编号 $c$ 的人的期望成功次数。

注意：编号 $c$ 是相对于问题 $(i, j)$ 的，也就是在子问题 $(i, j)$ 下，开锁的第 $c$ 个人。比如，$f_{i,j,0}$ 指对于问题 $(i, j)$ 中，开锁的第一个人（0-index）。稍后我们对 $c$ 的加减，是用于找到 $c$ 在另一个子问题中同一个人的新的编号。当最后访问答案 $f_{L,K,c}$ 时，这些人的编号就和题目对上了。

为了方便在模 $n$ 下运算，$c$ 统一用 $0$ 开始的下标。

接下来对每种情况考虑：

- $1$ 成功：有 $\frac{1}{i+j}$ 的概率（无论选到哪个锁，在 $i+j$ 个钥匙中只有一个能配对）。直接从 $f_{i-1,j,c-1}$ 转移。若 $c=0$，则 $c$ 就是开锁者，期望 $+1$。

- $1$ 失败了，不管 $1$ 选了真钥匙还是假钥匙，$2$ 固定了锁。概率为 $\frac{i+j-1}{i+j}\times\frac{i+j-1}{2i+j-2}$（$1$ 失败，$2$ 固定锁选钥匙）。从 $2$ 开始，尝试最多 $i+j-1$ 次后必定成功。由于剩下 $i+j-1$ 个钥匙中一定有一个是真的，所以在 $1$ 失败且固定锁的前提下，$\forall 1 \le l \le i+j-1$，在第 $l$ 次成功的无条件概率都是 $\frac{1}{i+j-1}$，并且最大尝试次数为 $i+j-1$。若从 $2$ 开始，在 $l$ 次尝试后成功，则当问题转化到 $(i-1,j)$ 时，$c$ 的编号会偏移到 $c-l-1$。所以枚举尝试次数 $l$（从第二人开始，在第 $l$ 次尝试时成功），从 $f_{i-1,j,c-l-1}$ 转移到 $f_{i,j,c}$。若 $l\equiv c\pmod N$，则说明 $c$ 为成功者，期望在 $f_{i-1,j,c-l-1}$ 的基础上 $+1$ 再转移。

- $1$ 选了真钥匙但失败：有 $\frac{i-1}{i+j}$ 的概率（无论选到哪个锁，真钥匙有 $i$ 个，错误的真钥匙有 $i-1$ 个）。$2$ 固定锁的情况已经在上面考虑过了，所以只用考虑 $2$ 固定钥匙。有 $\frac{i-1}{i+j}\times\frac{i-1}{2i+j-2}$ 的概率。和上面相似，枚举所用尝试次数 $l$ 并转移。不过这次，正确的锁只有 $i-1$ 个可能，也就是每个 $l$ 成功的概率都是 $\frac{1}{i-1}$，最大次数也是 $i-1$。

- $1$ 选了假钥匙：有 $\frac{j}{i+j}$ 的概率。$2$ 固定锁已经考虑过，所以这里考虑 $2$ 固定钥匙。有 $\frac{j}{i+j}\times\frac{i-1}{2i+j-2}$ 的概率。因为固定了假钥匙，所以此时一定会再尝试 $i-1$ 次，并且全部失败，发现它是假钥匙，转化到问题 $(i,j-1)$。成功次数不增，所以每个人都从 $f_{i,j-1,c-(i-1)-1}$ 转移并且不加成功次数。

为什么从 $2$ 开始，在第 $l$ 次尝试之后，$c$ 的编号变为 $c-l-1$？因为算上 $1$ 的尝试，一共有 $l+1$ 次尝试，也就是编号要偏移 $l+1$ 次，即为 $c-(l+1)$。

把每种情况的期望值乘上概率加一起即可。最后第 $i$ 个人（1-index）的答案即为 $f_{L,K,i-1}$。

转移方程：

$\begin{aligned}f_{i,j,c}=
&\frac{1}{i+j}(f_{i-1,j,c-1}+[c=0])+\\
&\frac{i+j-1}{i+j}\times\frac{i+j-1}{2i+j-2}\times(\sum\limits_{l=1}^{i+j-1}(\frac{1}{i+j-1}f_{i-1,j,c-l-1}+\frac{[c\equiv l\pmod N]}{i+j-1}))+\\
&\frac{i-1}{i+j}\times\frac{i-1}{2i+j-2}\times(\sum\limits_{l=1}^{i-1}(\frac{1}{i-1}f_{i-1,j,c-l-1}+\frac{[c\equiv l\pmod N]}{i-1}))+\\
&\frac{j}{i+j}\times\frac{i-1}{2i+j-2}\times f_{i,j-1,c-(i-1)-1}\end{aligned}$

化简（注意 $i+j$ 可以远大于 $N$，所以求和的时候可能轮了很多遍）：

$\begin{aligned}f_{i,j,c}=
&\frac{1}{i+j}(f_{i-1,j,c-1}+[c=0])+\\
&\frac{i+j-1}{(i+j)(2i+j-2)}\times(\sum\limits_{l=1}^{i+j-1}f_{i-1,j,c-l-1}+\sum\limits_{l=1}^{i+j-1}[c\equiv l\pmod N])+\\
&\frac{i-1}{(i+j)(2i+j-2)}\times(\sum\limits_{l=1}^{i-1}f_{i-1,j,c-l-1}+\sum\limits_{l=1}^{i-1}[c\equiv l\pmod N])+\\
&\frac{j(i-1)}{(i+j)(2i+j-2)}\times f_{i,j-1,c-i}\end{aligned}$

$\sum f$ 用前缀和优化，统计同余个数也能 $O(1)$ 做出。最终 $O(LKN)$。

---

最后一些细节看代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace io{using ll=long long;using ull=unsigned long long;
    ll read(){ll i=0,s=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-')s=-1;c=getchar();}
    while(c>='0'&&c<='9')i=i*10+c-'0',c=getchar();return i*s;}
    void write(ll i){ull u;char s[20];int n=0;if(i<0)putchar('-'),u=(ull)(-(i+1))+1ull;else u=i;
    do{s[n++]=u%10+'0',u/=10;}while(u);while(n)putchar(s[--n]);}
}
#define ll long long
#define subn(a, b) ((((a) - (b)) % n + n) % n)
#define addn(a, b) (((a) + (b)) % n)
#define sub(a, b) (((a) - (b) + M) % M)
#define add(a, b) (((a) + (b)) % M)
#define mul(a, b) ((a) * (b) % M)
#define inc(a, b) ((a) = add((a), (b)))
using io::read;
const int L = 5005, N = 55, K = 55;
const ll M = 1e9 + 7;
int n, l, k;
ll f[L][K][N], sum[L][K][N], inv[2 * L + K];
ll calcsum(int i, int j, int cl, int cr)
{
    if(cl > cr) return add(sub(sum[i][j][n - 1], sum[i][j][cl - 1]), sum[i][j][cr]);
    if(cl <= 0) return sum[i][j][cr];
    return sub(sum[i][j][cr], sum[i][j][cl - 1]);
}
ll circlesum(int i, int j, int cl, ll len) // c_l + c_l+1 + ... + c_l+len-1
{
    ll res = mul(len / n, sum[i][j][n - 1]);
    len %= n;
    if(!len) return res;
    return add(res, calcsum(i, j, cl, addn(cl, len - 1)));
}
ll circlecnt(int l, ll len, int c)
{
    ll res = len / n;
    len %= n;
    if(!len) return res;
    if(l + len - 1 >= n) return res + (c >= l || c <= l + len - 1 - n);
    return res + (l <= c && c <= l + len - 1);
}
int main()
{
    inv[1] = 1; for(int x = 2; x < 2 * L + K; ++x) inv[x] = M - M / x * inv[M % x] % M;
    n = read(), l = read(), k = read();
    for(int j = 0; j <= k; ++j) for(int c = 0; c < n; ++c)
    {
        f[1][j][c] = mul(circlecnt(0, 1 + j, c), inv[1 + j]);
        sum[1][j][c] = f[1][j][c];
        if(c) inc(sum[1][j][c], sum[1][j][c - 1]);
    }
    for(int i = 2; i <= l; ++i)
    {
        for(int j = 0; j <= k; ++j)
        {
            for(int c = 0; c < n; ++c)
            {
                inc(f[i][j][c], mul(inv[i + j], 
                    f[i - 1][j][subn(c, 1)] + (c == 0)
                ));
                inc(f[i][j][c], mul(
                    mul(i + j - 1, 
                        mul(inv[i + j], inv[2 * i + j - 2])
                    ), 
                    add(circlesum(i - 1, j, subn(c, i + j), i + j - 1), 
                        circlecnt(1, i + j - 1, c) // c-i-j ~ c-2
                    )
                ));
                inc(f[i][j][c], mul(
                    mul(i - 1, 
                        mul(inv[i + j], inv[2 * i + j - 2])
                    ), 
                    add(circlesum(i - 1, j, subn(c, i), i - 1), 
                        circlecnt(1, i - 1, c)
                    )
                ));
                inc(f[i][j][c], mul(
                    mul(
                        mul(j, i - 1),
                        mul(inv[i + j], inv[2 * i + j - 2])
                    ),
                    f[i][j - 1][subn(c, i)]
                ));
                sum[i][j][c] = f[i][j][c];
                if(c) inc(sum[i][j][c], sum[i][j][subn(c, 1)]);
            }
        }
    }
    for(int x = 1; x <= n; ++x) printf("%lld ", f[l][k][x - 1]);
    return 0;
}
```
