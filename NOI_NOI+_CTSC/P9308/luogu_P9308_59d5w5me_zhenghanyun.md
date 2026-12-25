这题被放到了校内 NOIp 模拟赛 T3，不会巧妙做法，暴力推了 $2$ 个多小时的式子过了，写篇题解纪念一下。

Upd on 2024-09-21：修改了一处笔误。

Upd on 2024-09-24：再次修改一处笔误。（~~由于这是一篇数学题题解，所以笔误有点多也是难免的~~）

题目链接：[Link](https://www.luogu.com.cn/problem/P9308)

## 题意简述

对于 $1 \le n \le 10 ^ 6$，求出下式的值：

$$f(n) = \sum \limits_{i = 1} ^ n \sum \limits_{j = 1} ^ n \sum \limits_{k = 1} ^ n [i + j + k = n] \operatorname{lcm}(i, \gcd(j, k))$$

## Step 1

首先，注意到枚举 $j, k$ 的值是不必要的，我们只关心 $j + k$ 和 $\gcd(j, k)$ 的值。

考虑当我们确定 $a = j + k$，$b = \gcd(j, k)$ 后，可能的 $(j, k)$ 对数，不难发现是 $\varphi(\frac{a}{b})$，其中 $b \mid a$ 且 $b \ne a$。

于是

$$f(n) = \sum \limits_{i = 1} ^ n \sum \limits_{d \mid n - i} \varphi(\frac{n - i}{d}) \operatorname{lcm}(i, d)$$

直接计算，时间复杂度视实现为 $\mathcal{O}(n ^ 2 \log ^ 2 n)$ 或 $\mathcal{O}(n ^ 2 \log n)$，可以获得 $20$ 分。

## Step 2

考虑调换 $d$ 和 $\frac{n - i}{d}$，得

$$f(n) = \sum \limits_{i = 1} ^ n \sum \limits_{d \mid n - i} \varphi(d) \operatorname{lcm}(i, \frac{n - i}{d})$$

然后转变枚举对象，枚举 $n - i$ 而不是 $i$，得

$$f(n) = \sum \limits_{i = 1} ^ n \sum \limits_{d \mid i} \varphi(d) \operatorname{lcm}(n - i, \frac{i}{d})$$

进一步调换求和顺序，枚举 $i$ 是 $d$ 的几倍，得

$$f(n) = \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{n}{d} \rfloor} \operatorname{lcm}(n - id, i)$$

接着枚举 $\gcd(n - id, i)$，打开 $\operatorname{lcm}$，得

$$f(n) = \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{n}{d} \rfloor} \sum \limits_{k = 1} ^ n [\gcd(n - id, i) = k] \frac{(n - id)i}{k}$$

调换求和顺序，注意到 $\gcd(n - id, i) = \gcd(n, i)$，枚举 $i$ 是 $k$ 的几倍，得

$$f(n) = \sum \limits_{k \mid n} \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{n}{kd} \rfloor} [\gcd(\frac{n}{k}, i) = 1] (n - ikd)i$$

这个时候调换 $k$ 和 $\frac{n}{k}$，得

$$f(n) = \sum \limits_{k \mid n} \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} [\gcd(k, i) = 1] (n - \frac{nid}{k})i$$

中间的 $[\gcd(k, i) = 1]$ 直接用莫比乌斯反演的经典结论，得

$$f(n) = \sum \limits_{k \mid n} \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} \sum \limits_{s \mid k, s \mid i} \mu(s) (n - \frac{nid}{k})i$$

套路调换求和顺序，枚举 $k, i$ 是 $s$ 的几倍，得

$$f(n) = \sum \limits_{s \mid n} (\mu(s) \cdot s) \sum \limits_{k \mid \frac{n}{s}} \sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} (n - \frac{nid}{k})i$$

我们把后半部分拿出来：

$$\sum \limits_{d = 1} ^ n \varphi(d) \sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} (n - \frac{nid}{k})i = \sum \limits_{d = 1} ^ n \varphi(d) (n(\sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} i) - \frac{nd}{k}(\sum \limits_{i = 1} ^ {\lfloor \frac{k}{d} \rfloor} i ^ 2))$$

令

$$g(n) = \sum \limits_{i = 1} ^ n i = \frac{i(i + 1)}{2}$$

$$h(n) = \sum \limits_{i = 1} ^ n i ^ 2 = \frac{n(n + 1)(2n + 1)}{6}$$

则后半部分写为

$$\sum \limits_{d = 1} ^ n \varphi(d) (n \cdot g(\lfloor \frac{k}{d} \rfloor) - \frac{nd}{k} \cdot h(\lfloor \frac{k}{d} \rfloor))$$

使用乘法分配律将 $\varphi(d)$ 乘进求和式里，得

$$\sum \limits_{d = 1} ^ n (n \cdot \varphi(d) \cdot g(\lfloor \frac{k}{d} \rfloor) - \frac{nd \cdot \varphi(d)}{k} \cdot h(\lfloor \frac{k}{d} \rfloor))$$

拆分成两部分，令

$$P = \sum \limits_{d = 1} ^ n (n \cdot \varphi(d) \cdot g(\lfloor \frac{k}{d} \rfloor))$$

$$Q = \sum \limits_{d = 1} ^ n (\frac{nd \cdot \varphi(d)}{k} \cdot h(\lfloor \frac{k}{d} \rfloor))$$

将两部分化简，分离常数项和变量（暂时视 $k$ 为常数项），得

$$P = n \sum \limits_{d = 1} ^ n \varphi(d) \cdot g(\lfloor \frac{k}{d} \rfloor)$$

$$Q = \frac{n}{k} \sum \limits_{d = 1} ^ n d \cdot \varphi(d) \cdot h(\lfloor \frac{k}{d} \rfloor)$$

不难发现 $P, Q$ 都可以使用整除分块在 $\mathcal{O}(\sqrt n)$ 的时间复杂度内计算。

带入原式计算，时间复杂度为 $\mathcal{O}(n \sqrt n \log ^ 2 n)$，可以获得 $40$ 分。

## Step 3

注意到 Step 2 中得到的 $P, Q$ 是只与 $k$ 有关的函数，是可以预处理的。

那么时间复杂度变为 $\mathcal{O}(n \sqrt n + n \log ^ 2 n)$，可以获得 $60$ 分。

## Step 4

我们暂时不去考虑如何快速预处理 $P(k), Q(k)$，先思考如何将后半部分的复杂度从 $2 \log$ 优化到 $1 \log$。

首先将 $P(k), Q(k)$ 带回原式，得

$$f(n) = \sum \limits_{s \mid n} (\mu(s) \cdot s) \sum \limits_{k \mid \frac{n}{s}} (P(k) - Q(k))$$

然后可以预处理，令

$$R(n) = \sum \limits_{k \mid n} (P(k) - Q(k))$$

可以在 $\mathcal{O}(n \log n)$ 的时间复杂度内完成这个预处理。

那么

$$f(n) = \sum \limits_{s \mid n} (\mu(s) \cdot s) R(\frac{n}{s})$$

也可以 $\mathcal{O}(n \log n)$ 计算。

时间复杂度 $\mathcal{O}(n \sqrt n + n \log n)$，瓶颈在于预处理 $P(k), Q(k)$。

## Step 5

接下来只需要实现快速预处理 $P(k), Q(k)$ 的值即可。

以 $P(k)$ 为例，由上式

$$P(k) = \sum \limits_{d = 1} ^ n (n \cdot \varphi(d) \cdot g(\lfloor \frac{k}{d} \rfloor))$$

假如我们去枚举 $d$，对每个 $k$ 计算贡献，那么对于 $\lfloor \frac{k}{d} \rfloor$ 相同的贡献相同。

这样直接枚举 $\lfloor \frac{k}{d} \rfloor$ 的值，就将原问题转化为了 $\mathcal{O}(n \log n)$ 段区间加。

直接使用差分即可。

预处理 $Q(k)$ 同理，需要注意的是先不要计算前面的系数 $\frac{1}{k}$，最后再乘进来。

自此，时间复杂度已经做到了严格的 $\mathcal{O}(n \log n)$。

代码很好写，自己写得比较丑，就不放了。
