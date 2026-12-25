##### P4270

[题目链接](https://www.luogu.com.cn/problem/P4270)

观察到每层是独立的（即每层的不会在操作后跑到其他层），所以肯定是成循环结构。由于第 $i$ 层的会往前跑 $i$ 步，所以循环节大小应该是 $\gcd(i,n)$ 的因数。并且，第 $i-1$  层的循环节肯定是第 $i$ 层循环节的因数（因为每次有第 $i$ 层的时候第 $i-1$ 层必须有）。所以有 $d_{i-1} | d_i,d_i|i,d_{i-1} |i-1,d_i,d_{i-1}|n$。又因为 $\gcd(i,i-1)=1,d_i|i,d_{i-1}|i-1$。所以 $d_{i-1}=1$（所以符合要求的序列最多只有两种数 $(m-1),m$）。令最高层为 $m$，那么枚举 $m$，这时循环节为 $\gcd(m,n)$ 的因数，也就是说，这 $\gcd(m,n)$ 随便怎么放，那么有 $2^{\gcd(m,n)}$ 种选择，去掉全部放 $m$ 的，答案就是 $1+\sum\limits_{i=1}^{n-1}(2^{\gcd(i,n)}-1)=-n+2+\sum\limits_{i=1}^{n-1}2^{\gcd(i,n)}=-n+2-2^n + \sum\limits_{d|n}2^d \varphi(\dfrac{n}{d})$。设 $d = \prod {p_i}^{e_i}$，则 $ans = -n+2-2^n + \sum\limits_{d | n} 2^{\frac{n}{d}} (d\prod \dfrac{p_{i}-1}{p_i})$。复杂度 $\Theta(\sqrt{n} \log{n})$。
