# P1520 因式分解 题解
本蒟蒻作为一个数学盲，看到这道题的题解的时候是真的难受，基本看不懂。所以这篇题解我将所有前置知识和证明都帮大家找好了，并进行了简化。

## 一、前置知识
以下是前置知识的概要，如果你已经会了，可以跳过这个部分。
- [x] 莫比乌斯函数以及莫比乌斯反演
- [x] 分圆多项式以及其性质

:::::info[前置知识]
### 1. 莫比乌斯反演
莫比乌斯反演是数论中的重要内容。对于一些函数 $f(n)$，如果很难直接求出它的值，而容易求出其倍数和或约数和 $g(n)$，那么可以通过莫比乌斯反演简化运算，求得 $f(n)$ 的值。

#### 莫比乌斯函数
莫比乌斯函数（Möbius 函数）定义为：
$$\mu (n) = \begin{cases}
   1 & (n=1) \\
   0 & (n\text{ 能被大于 1 的平方数整除}) \\
   (-1)^k & (n \text { 为 } k \text { 个素因数的乘积})
\end{cases}$$

##### 求莫比乌斯函数的值的方法
求莫比乌斯函数的值的方式有两种：
- 第一种就是暴力求解，通过分解只因是直接计算，适用于求单个数的 $\mu(n)$，时间复杂度为 $O(\sqrt {n})$。
- 第二种方式是预处理 $1 \sim n$ 的所有 $\mu (n)$，可以通过线性筛在 $O(n)$ 的复杂度计算出所有值。

当然了，对于这道题题来说两种方法都可以，所以我们可以忽略掉第二种方式。

#### 莫比乌斯函数的性质
::::info[性质]{open}
对于正整数 $n$，有
$$
\sum_{d \mid n} \mu(d) = [n = 1] = 
\begin{cases}
1, & n = 1, \\
0, & n \neq 1.
\end{cases}
$$
::::
::::success[证明]
令 $n = \prod_{i=1}^k p_i^{c_i}$，设 $ n' = \prod_{i=1}^k p_i$。根据二项式定理，有
$$
\sum_{d \mid n} \mu(d) = \sum_{d \mid n'} \mu(d) = \sum_{i=0}^k \binom{k}{i} (-1)^i = (1 + (-1))^k = [k = 0] = [n = 1].
$$
::::
#### 莫比乌斯反演
莫比乌斯反演是莫比乌斯函数的最常用的场景。

::::info[莫比乌斯反演]{open}
设 $f(x), g(x)$ 为两个数论函数，则有：
$$f(n)=\sum _{d\mid n} g(d) \Leftrightarrow g (n)=\sum_{d\mid n} \mu\left( \frac {n}{d}\right)f(d)$$
::::

::::success[证明]
可以直接代入硬算：
$$\begin{align*}\sum_{d \mid n} \mu\left(\frac{n}{d}\right) f(d) &= \sum_{d \mid n} \mu\left(\frac{n}{d}\right) \sum_{k \mid d} g(k) \\ &= \sum_{k \mid n} g(k) \sum_{d} [k \mid d \mid n] \mu\left(\frac{n}{d}\right) \\&= \sum_{k \mid n} g(k) \sum_{d \mid n} \left[\frac{n}{d} \mid \frac{n}{k}\right] \mu\left(\frac{n}{d}\right) \\&= \sum_{k \mid n} g(k) \left[\frac{n}{k} = 1\right] \\&= g(n).\end{align*}$$
::::

### 2. 分圆多项式
#### 本原单位根
要说分圆多项式，当然要先说本原单位根。

对于方程 $x^n-1=0$ 在虚数范围内有 $n$ 个根，我们设为 $\omega_1, \omega_2, \omega_3, \cdots, \omega_n$。

同时，我们知道：
$$
\varepsilon = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}
$$
且 $\omega_i = \varepsilon^i$。

(这个东西的证明我是真没办法了，背结论就行了。)

对于 $n$ 次单位根 $\omega$，定义 $\operatorname{ord}(\omega)$ 是满足 $\omega^k = 1$ 的最小正整数 $k$，那么有 $\operatorname{ord}(\varepsilon) = n$，且对任意的 $n$ 次单位根，它的阶必然能整除 $n$。

我们称 $\operatorname {ord}$ 函数值为 $n$ 的 $n$ 次单位根为 **$n$ 次本原单位根**。$n$ 次本原单位根当然（一般）不止 $\varepsilon$ 一个，事实上，若 $d$ 是与 $n$ 互素的正整数，则
$$
\varepsilon^{dk} = 1 \iff n \mid dk \iff n \mid k
$$
从而 $\operatorname{ord}(\varepsilon^d) = n$，$\varepsilon^d$ 为一个 $n$ 次本原单位根。

于是我们立刻得到：
> $n$ 次本原单位根有 $\varphi(n)$ 个。

#### 分圆多项式
给定正整数 $n$，我们定义 **$n$ 级分圆多项式**
$$
\Phi_n(x) = (x - \varepsilon_1)(x - \varepsilon_2)\cdots(x - \varepsilon_{\varphi(n)})
$$
其中 $\varepsilon_1, \varepsilon_2, \dots, \varepsilon_{\varphi(n)}$ 是全部 $n$ 次本原单位根。则 $\Phi_n(x)$ 是一个 $\varphi(n)$ 次多项式，它的一些简单性质将在下一节进行介绍。

下面是几个例子：
- $\Phi_1(x) = x - 1$
- $\Phi_2(x) = x + 1$
- $\Phi_3(x) = x^2 + x + 1$
- $\Phi_4(x) = x^2 + 1$
- $\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$
- $\Phi_6(x) = x^2 - x + 1$

我们不难发现分圆多项式有不可约行，具体证明见下：
::::success[证明]
反证，设 $\Phi_n(x) = f(x)g(x)$，其中 $f, g$ 均是首一多项式，且 $f(x) \neq 1$ 且不可约。证明思路是得出 $\Phi_n$ 的所有根均为 $f$ 的根，进而有 $\Phi_n(x) = f(x)$。

设 $z$ 是 $f(x)$ 的一个根，$p$ 是一个与 $n$ 互素的素数，那么 $z^p$ 是 $\Phi_n(x)$ 的根，即是 $f(x)$ 或 $g(x)$ 的根。

下面假设 $z^p$ 是 $g(x)$ 的根，从而导出矛盾。由假设得 $z$ 是 $f(x)$ 和 $g(x^p)$ 的公共根，从而有 $f(x) \mid g(x^p)$，设 $g(x^p) = f(x)h(x)$，那么
$$
f(x)h(x) \equiv g(x^p) \equiv g(x)^p \pmod{p}
$$
（使用 Lucas 定理）。

设 $x^n - 1 = \Phi_n(x)r(x)$，那么
$$
x^n - 1 \equiv f(x)g(x)r(x) \pmod{p}.
$$
由域上多项式的分解的唯一性，$f(x)$ 作为模 $p$ 意义下的多项式，其每个不可约因子 $u(x) \mid g(x)^p$，因而也有 $u(x) \mid g(x)$，这说明 $x^n - 1$ 在模 $p$ 意义下有重因式 $u(x)$，即 $x^n - 1 \equiv 0 \pmod{p}$ 有重根，与 $\gcd(n,p) = 1$ 矛盾。

故 $z^p$ 只能是 $f(x)$ 的根，由此可得 $\Phi_n$ 的所有根均为 $f$ 的根，故 $\Phi_n(x) = f(x)$，即 $\Phi_n(x)$ 是不可约多项式。
::::
#### 分圆多项式的性质
分圆多项式的性质有很多，这道题用到的只有以下这一个：
::::info[关键性质]{open}
对于任意正整数 $n$，有：
$$x^n-1=\sum _{d\mid n}\Phi_d(x)$$
::::
::::success[证明]
令 $\varepsilon = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}$，则：
$$
x^n - 1 = (x - \varepsilon)(x - \varepsilon^2)\cdots(x - \varepsilon^n)
$$

一方面，对 $k = 1,2,\dots,n$，$\varepsilon^k$ 是 $\mathrm{ord}(\varepsilon^k)$ 次本原单位根且 $\mathrm{ord}(\varepsilon^k) \mid n$，从而 $x - \varepsilon^k$ 是右边某一项的因式，于是我们得到了：
$$
x^n - 1 \;\Big|\; \prod_{d \mid n} \Phi_d(x)
$$

另一方面，若 $\omega$ 既为 $a$ 次本原单位根，又为 $b$ 次本原单位根，则 $\omega^a = 1, \omega^b = 1$，进而由本原单位根定义有 $a \ge b, b \ge a$，则 $a = b$。那么当 $a \neq b$ 时，$(\Phi_a(x), \Phi_b(x)) = 1$。对 $n$ 的任意因子 $d$，$\Phi_d(x) \mid x^n - 1$，故：
$$
\prod_{d \mid n} \Phi_d(x) \;\Big|\; x^n - 1
$$

又这两个多项式都是首一的，从而我们证明了：
$$
x^n - 1 = \prod_{d \mid n} \Phi_d(x)
$$
::::
:::::

## 二、思路
根据分圆多项式的关键性质，我们可得：
$$x^n - 1 = \prod_{d \mid n} \Phi_d(x)$$

我们发现问题的关键无非就是解决这个关键的问题：
> 如何求出 $\Phi_n(x) (n \in \Z^+)$。

那我们再来仔细地观察一下这个式子，我们可以对两边取对数：
$$\ln (x^n-1) = \ln \left(\prod_{d\mid n}\Phi_d(x)\right)$$

根据高中必修一中的知识：$\ln (a) + \ln (b) = \ln (ab)$ 可以轻松推导出：
$$\ln (x^n-1) = \sum_{d \mid n} \ln (\Phi_d(x))$$

这个是不是很像莫比乌斯反演的公式了？于是我们直接设 $f(n) = \ln(x^n-1), g (d) = \ln (\Phi_d(x))$。

好，那么此时原式变为：
$$f(n) = \sum_{d \mid n} g (d) \Leftrightarrow g (n)=\sum_{d\mid n} \mu\left( \frac {n}{d}\right)f(n)$$

我们代入 $f(n)$ 和 $g(n)$ 得到：
$$\ln (\Phi_n(x))=\sum_{d \mid n} {(x^d-1)}\mu \left( \frac {n}{d}\right)$$

最后，我们再次取对数，可得：
$$\Phi_n(x) = \prod_{d \mid n} (x^d-1)^{\mu \left( \frac{n}{d}\right)}$$

然后再简化一下递推式可得：
$$
\begin{aligned}
\Phi_n(x) &= \prod_{d \mid n} (x^{\frac {n}{d}} - 1)^{\mu\left(d\right)} \\
&= (-1)^{\sum_{d \mid n} \mu\left(\frac{n}{d}\right)} \prod_{d \mid n} (1 - x^{\frac{n}{d}})^{\mu\left(d\right)} \\
&= (-1)^{[n=1]} \prod_{d \mid n} (1 - x^{\frac{n}{d}})^{\mu\left(d\right)}
\end{aligned}
$$

此时，我们发现对于 $\mu (d)$ 总共就三种情况：
1. $\mu (d) = 0$，此时这个 $d$ 对答案没有任何影响。
2. $\mu (d) = 1$，此时这个式子要乘上 $1-x^{\frac {n} {d}}$。
3. $\mu (d) = -1$，此时这个式子要乘上 $\frac {1} {1-x^{\frac {n} {d}}}$。

## 三、代码
第一步，我们要求出 $\mu (x)$，运用莫比乌斯函数的积性的性质，可以线性筛，时间复杂度为 $O(n)$：

::::info[Step 1 Code]
```cpp
void init_mu (int n) {
    mu [1] = 1; bool prime [N];
    vector <int> primes;
    memset (prime, true, sizeof (prime));
    for (int i = 2; i <= n; i ++) {
        if (prime [i]) {
            primes.push_back (i);
            mu [i] = -1;
        }
        for (int p : primes) {
            if (i * p > n) break;
            prime [i * p] = false;
            if (i % p == 0) {
                mu [i * p] = 0;
                break;
            } else mu [i * p] = - mu [i];
        }
    }
}
```
::::

第二步，我们要想办法求出 $\Phi_n(x)$。首先我们知道 $\Phi_n(x)$ 为多项式，那如何去存储多项式呢？应该都能想到，用数组来存，只存系数即可。

然后我们就直接套公式即可，多项式相乘应该不是非常难。
::::info[Step 2 Code]
```cpp
vector <int> work (int n) {
    vector <int> ans (n + 1);
    if (n == 1) {
        ans [0] = -1;
        ans [1] = 1;
        return ans;
    }
    vector <int> f1, f2;
    ans [0] = 1;
    for (int i = 1; i <= n; i ++) {
        if (n % i != 0) continue;
        if (mu [i] == 1) f1.push_back (n / i);
        else if (mu [i] == -1) f2.push_back (n / i);
    }
    for (int i = 0; i < f1.size (); i ++)
        for (int j = n; j >= f1 [i]; j --)
            ans [j] -= ans [j - f1 [i]];
    for (int i = 0; i < f2.size (); i ++)
        for (int j = f2 [i]; j <= n; j ++)
            ans [j] += ans [j - f2 [i]];
    while (!ans [ans.size () - 1])
        ans.pop_back();
    return ans;
}
```
::::

第三步，我们要循环我们所需要用的 $\Phi_n(x)$，在排序后输出。至于排序，就是题目怎么说，你就怎么做即可。
::::info[Step 3 Code]
```cpp
bool cmp (const vector <int> &a, const vector <int> &b) {
    if (a.size () != b.size ())
        return a.size () < b.size ();
    for (int i = a.size () - 1; i >= 0; i --) {
        if (abs (a [i]) != abs (b [i]))
            return abs (a [i]) < abs (b [i]);
        else if ((a [i] > 0) && (b [i] < 0))
            return false;
        else if ((a [i] < 0) && (b [i] > 0))
            return true;
    }
    return 0;
}
for (int i = 1; i <= n; i ++) {
    if (n % i != 0) continue;
        ans.push_back (work (i));
}
sort (ans.begin (), ans.end (), cmp);
```
::::

最后，我们要输出，输出的时候细节比较多，关键是正负号和 $\pm 1$ 的问题，注意一下。
::::info[Step 4 Code]
```cpp
void print (vector <int> &a) {
    cout << "(";
    for (int i = a.size () - 1; i >= 0; i --) {
        if (a [i] == 0) continue;
        if (a [i] > 0) {
            if (i != a.size () - 1) cout << '+';
            if (a [i] != 1 || (a [i] == 1 && i == 0))
                cout <<  a [i];
        }
        if (a [i] < 0) {
            if (a [i] != -1 || (a [i] == -1 && i == 0))
                cout << a [i];
            else cout << '-';
        }
        if (i == 1) cout << 'x';
        if (i > 1) cout << "x^" << i;
    }
    cout << ")";
}
for (int i = 0; i < ans.size (); i ++)
    print (ans [i]);
```
::::

最后奉上完整代码：
::::success[AC Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5005;
int n, tot, mu[N], cnt;
bool vis[N];
vector <vector <int>> ans;
bool cmp (const vector <int> &a, const vector <int> &b) {
    if (a.size () != b.size ())
        return a.size () < b.size ();
    for (int i = a.size () - 1; i >= 0; i --) {
        if (abs (a [i]) != abs (b [i]))
            return abs (a [i]) < abs (b [i]);
        else if ((a [i] > 0) && (b [i] < 0))
            return false;
        else if ((a [i] < 0) && (b [i] > 0))
            return true;
    }
    return 0;
}
void init_mu (int n) {
    mu [1] = 1; bool prime [N];
    vector <int> primes;
    memset (prime, true, sizeof (prime));
    for (int i = 2; i <= n; i ++) {
        if (prime [i]) {
            primes.push_back (i);
            mu [i] = -1;
        }
        for (int p : primes) {
            if (i * p > n) break;
            prime [i * p] = false;
            if (i % p == 0) {
                mu [i * p] = 0;
                break;
            } else mu [i * p] = - mu [i];
        }
    }
}
vector <int> work (int n) {
    vector <int> ans (n + 1);
    if (n == 1) {
        ans [0] = -1;
        ans [1] = 1;
        return ans;
    }
    vector <int> f1, f2;
    ans [0] = 1;
    for (int i = 1; i <= n; i ++) {
        if (n % i != 0) continue;
        if (mu [i] == 1) f1.push_back (n / i);
        else if (mu [i] == -1) f2.push_back (n / i);
    }
    for (int i = 0; i < f1.size (); i ++)
        for (int j = n; j >= f1 [i]; j --)
            ans [j] -= ans [j - f1 [i]];
    for (int i = 0; i < f2.size (); i ++)
        for (int j = f2 [i]; j <= n; j ++)
            ans [j] += ans [j - f2 [i]];
    while (!ans [ans.size () - 1])
        ans.pop_back();
    return ans;
}
void print (vector <int> &a) {
    cout << "(";
    for (int i = a.size () - 1; i >= 0; i --) {
        if (a [i] == 0) continue;
        if (a [i] > 0) {
            if (i != a.size () - 1) cout << '+';
            if (a [i] != 1 || (a [i] == 1 && i == 0))
                cout <<  a [i];
        }
        if (a [i] < 0) {
            if (a [i] != -1 || (a [i] == -1 && i == 0))
                cout << a [i];
            else cout << '-';
        }
        if (i == 1) cout << 'x';
        if (i > 1) cout << "x^" << i;
    }
    cout << ")";
}
int main () {
    cin >> n;
    init_mu (n);
    if (n == 1) {
        cout << "x-1";
        return 0;
    }
    for (int i = 1; i <= n; i ++) {
        if (n % i != 0) continue;
        ans.push_back (work (i));
    }
    sort (ans.begin (), ans.end (), cmp);
    for (int i = 0; i < ans.size (); i ++)
        print (ans [i]);
}
```
::::
~~管理员你看我写得这么多就放我过吧！~~
