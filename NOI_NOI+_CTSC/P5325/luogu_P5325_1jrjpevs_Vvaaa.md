## [P5325 Min_25筛](https://www.luogu.com.cn/problem/P5325) 题解

这个板子可太板子了，题解已经有了对于 Min_25，PN筛 等讲解，我就来讲讲洲阁筛吧 QwQ

# 洲阁筛

## 简介
洲阁筛是一种能在亚线性时间复杂度内求出大多数**积性函数前缀和**的筛法，与 Min_25 筛类似。

**时间复杂度**为 $O(\frac{n^{3/4}}{\log{n}} )$。

要求：$f(p)$ 是关于质数 $p$ 的能快速求解的积性函数，并且 $f(p^{e})$ 可以快速求值， 适用范围很广。

注：文章中的 $p_l$ 表示第 $l$ 个质数，所写 $p$ 均为质数，$m$ 为 $\sqrt{n}$ 内质数个数。


## 思路

对于本题我们考虑将 $f$ 拆成两个函数，$f_1(p) = p$ 和 $f_2(p) = p ^2$ 两个完全积性函数处理出来相减就行。

核心思想基于**根号分治**。

对于一个正整数 $n$，其至多有一个 $>\sqrt{n}$ 的质因子，那么我们就考虑**将 $[1,n]$ 区间拆分成是否有 $>\sqrt{n}$ 的质因子两个部分** ，即

$$
\sum_{i=1}^n f(i) = 
\underbrace{\sum_{\substack{i=1 \\ \exists p > \sqrt{n}, p \mid i}}^n f(i)}_{\text{第一部分：含大质数}} + 
\underbrace{\sum_{\substack{i=1 \\ \forall p \mid i, p \le \sqrt{n}}}^n f(i)}_{\text{第二部分：不含大质因子}}
$$

严谨的写出来长这样

$$
\sum_{i=1}^{n} f(i) = \sum_{i=1}^{n} \left[\exists d \in (\sqrt{n},n] \cap \mathbb{P}, d \mid i\right] f(i) + \sum_{i=1}^{n} \left[\forall d \in (\sqrt{n},n] \cap \mathbb{P}, d \nmid i\right] f(i)
$$

### 第一部分

这部分与 Min_25 相同，我们同样考虑引入一个~~神圣的~~式子。

 $$g(t, l) = \sum_{i = 1}^{t} f(i) [min_{p|i} p>p_{l}]$$
 

 艾弗森括号中的表示的是 $i$ 的最小质因子大于第 $l$ 个质数，这样就**统计到所有不被前 $l$ 个质数整除的 $f(i)$ 的和**啦。
 
 思考递推：
 
 基于容斥原理，在 $l-1$ 的基础上加入了 $p_l$，那么我们需要减去所有最小质因子为 $p_l$ 的所有 $f$ 的值。
 
 不妨设这个数为 $x$，$k$ =$\frac{t}{p_l}$，为保证 $p_l$ 为最小质因子，$k$ 不能被前 $l-1$ 个质数整除，其值为 $f$($x$) 。 

利用完全积性：

$\begin{aligned}
f(x) &= f(p_l) \cdot f(k) \\
&= f(p_l) \cdot \sum_{k \le \left\lfloor \frac{t}{p_l} \right\rfloor} f(k) \cdot [k\text{不被前}l-1\text{个质数整除}] \\
&= f(p_l) \cdot g\left( \left\lfloor \frac{t}{p_l} \right\rfloor, l-1 \right)
\end{aligned}$

那么第一部分答案就是： 

$$\sum_{i=1}^{\sqrt{n}} f(i) \cdot g(\left\lfloor\frac{n}{i}\right\rfloor , m)$$

发现当 $p_l^2 >t$ 时，$\lfloor{\frac{t}{p_l}}\rfloor < p_l$，$g\left( \left\lfloor\frac{t}{p_l} \right\rfloor, l-1 \right)$ 中与前 $l-1$ 个质数互质的只有 $1$，此时递推式就变成了：

$   g(t,l) = g(t,l-1) - f(p_l)\cdot1$

复杂度分析：第一部分对每个质数 $p \le \sqrt{n}$ 需要遍历所有 $\lfloor n/i \rfloor \ge p^2$ 的值，这样的 $i$ 大约有 $O(\sqrt{n/p})$ 个，对所有质数求和并积分可得 $O(\frac{n^{3/4}}{\log n})$。第二部分类似。具体证明可参考相关论文。

###  第二部分

再引入一个~~美妙的~~式子。

$$h(t,l) = \sum_{i=1}^{t} \left[i = \prod_{j=l}^{m} p_j^{e_j}, e_j \in \mathbb{N}\right] f(i)$$

艾弗森括号中代表所有满足质因子全部来自 $p_l$ 到 $p_m$ 的数的 $f$ 值之和，这部分**统计的是 $[1,t]$ 的所有只含有质因子 $p_l$ 到 $p_m$ 的数的 $f$ 值之和**。


 思考这个如何转移：
 
 考虑一个类似背包 dp，或者生成函数的思想：

对于质因子 $p_l$，选择取或不取，若不取，它们的质因子就只能是 $p_{l+1}$ 及其后面的数，直接转移，就是 $h(t,l+1)$。

若取，那么我们可以选取其任意正整数次幂，就是取 $e$ 个 $p_l$，其值为 $f(p_l^e)$，剩下的部分即为 $\lfloor{\frac{t}{p_l^e}}\rfloor$，其也需要满足质因子大于 $p_{l}$，其贡献便是 $h(\lfloor\frac{t}{p_l^e}\rfloor ,l+1)$，那么使用 $p_l$ 的贡献就是对所有可能的 $e$ 求和。

$$h(t,l) = h(t,l+1) + \sum_{e \in \mathbb{N}^*  p^e_l≤t} f(p_l^e) \cdot h ( \lfloor\frac{t}{p_l^e}\rfloor,l+1)$$

第二部分答案就是 $h(n,1)$。

发现当 $p_l > t$ 时，能用 $p_l$ 到 $p_m$ 拼成的数只有 1，此时 $h(t,l) = 1$。

同理当 $p_l^2 >t$ 时 $h(t,l) = h(t,l+1) + f(p_l)$。

## *代码实现*

**离散化**：用整除分块优化的同时，用一个数组存下所有值，用两个数组 $id1$ 和 $id2$ 两个数组存下标，$id1$ 存 $n/l≤\sqrt{n}$ 时的下标，当 $n/l ≥ \sqrt{n}$ 时有，由于值可能很大，所以反过来用 $n/(n/l)$ 保存所有 $n/l$ 的下标。

```c
 for (int l = 1, r; l <= n; l = r + 1) {
        r = n / (n / l);
        divi[++tot] = n / l;
        if (divi[tot] <= sqr) id1[divi[tot]] = tot;
        else id2[n / divi[tot]] = tot;
    }

```
**滚动数组**：发现两个函数值 $l$ 这一维只由前一个决定，只开一维数组就好。

**初始化**：$g1$、$g2$ 的初始值分别为 $\sum_{i=1}^{t} i^2$ 和 $\sum_{i=1}^{t} i$， 对应 $g(t,0)$ (不考虑质数限制时的前缀和）。

这里只展示两个关键部分，线性筛预处理质数和 $f$ 数组、快速幂求逆元等部分和Min_25大体一致。
```c
 int m = upper_bound(prime + 1, prime + cnt + 1, sqr) - prime - 1;//你会define int long long的对吧
//第一部分
    for (int i = 1; i <= m; i++) {
        int p = prime[i];
        int fp = p;
        int fp2 = fp * fp % mod;
        int j = 1;
   // 处理 t >= p^2 的情况
        while (j <= tot && divi[j] >= p * p) {
            int t = divi[j];
            int q = t / p;
            int idq = (q <= sqr) ? id1[q] : id2[n / q];
            g1[j] = (g1[j] - fp2 * g1[idq] % mod + mod) % mod;
            g2[j] = (g2[j] - fp * g2[idq] % mod + mod) % mod;
            j++;
        }
     //p^2 > t 简化递推式
        while (j <= tot && divi[j] >= p) {
            g1[j] = (g1[j] - fp2 + mod) % mod;
            g2[j] = (g2[j] - fp + mod) % mod;
            j++;
        }
    }
//第二部分
    for(int i = 1;i <= tot; i++ )h[i] = 1;//将h初始化为1
    for (int i = m; i >= 1; i--) {
        int p = prime[i];
        int fp = p % mod;
        int fval = fp * ((fp - 1 + mod) % mod) % mod;
        int j = 1;
        while (j <= tot && divi[j] >= p * p) {
            int t = divi[j];
            int pe = p;
            while (pe <= t) {//枚举e次
                int fpe = pe * ((pe - 1 + mod) % mod) % mod;
                int tmp = t / pe;
                int idk = (tmp <= sqr) ? id1[tmp] : id2[n / tmp];
                h[j] = (h[j] + fpe * h[idk] % mod) % mod;
                if (pe > t / p ) break; 
                pe *= p;
            }
            j++;
        }
      
        while (j <= tot && divi[j] >= p) {
            h[j] = (h[j] + fval) % mod;
            j++;
          //p^2 >t 只能取e =1
        }
    }
  //最后答案
    int part1 = 0;
    for (int i = 1; i <= sqr; i++) {
        int fi = f[i];                     //这里f[i]值在线性筛时处理即可
        int t = n / i;
        int id = (t <= sqr) ? id1[t] : id2[n / t];
        int g = (g1[id] - g2[id] + mod) % mod;
        part1 = (part1 + fi * g % mod) % mod;
    }

    int idn = (n <= sqr) ? id1[n] : id2[1];
    int part2 = h[idn];
    int ans = (part1 + part2) % mod;
```


参考讲解 [oi.wiki](https://oi.wiki/math/number-theory/zhou/)

#### **其他注意事项**

本题解中对 $g$ 函数的定义包括 $f(1)$ ，本题 $f(1)$ 值为 $0$，所以不影响。

网上现有的对洲阁筛运用很灵活，你只要保证构造的方程可以求解并且不漏项就好喵~ 其他关于洲阁筛的讲解：

[JiaZp的博客](https://www.cnblogs.com/JiaZP/p/14219827.html)



[SP20174题解](https://www.luogu.com.cn/article/4ajoise1)
