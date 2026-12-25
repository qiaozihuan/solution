这个函数比较奇怪，不知道它什么时候有解。

首先了解两个性质：

$$f(a,b)=f(b,a)$$
$$f(ax,bx)=f(a,b)$$

先从有解的情况往前推。$f(x,x)=0$，就有 $f(3x,x)=1$，有 $f(\frac{7}{2}x,\frac{1}{2}x)=2$ 和 $f(\frac{5}{2}x,\frac{3}{2}x)=2$，0我们把它写成 $f(7x,x)=2$ 和 $f(5x,3x)=2$。

其实这里已经能发现一个性质：

我们再写出一个 $f=3$ 的例子：$f(15x,x)=3$，这里 $f$ 的取值规律已经很明显了。我们猜测：若 $\gcd(a,b)=1$，且 $a+b=2^k$，那么 $f(a,b)=f(ax,bx)=k-1$。我们发现，其实互质也可以表示为 $x,y<2^k$ 且 $x,y$ 都为奇数。

简单验证一下这个结论，任何满足 $a+b=2^k,\gcd(a,b)=1$ 的取值，设 $a > b$，有

$$f(a,b)=f(a-b,2b)+1=f(2^k-2b,2b)+1=f(2^{k-1}-b,b)+1$$

得到的 $2^{k-1}-b+b=0$，且这两数都是小于 $2^{k-1}$ 的奇数。这样不断往后推，得到 $f(1,1)=0$。递归次数 $k-1$ 次。

还记得最初的两个性质吗？我们结论都是基于这两个性质上的。我们重点说第二个性质，其实有解的情况在不断举例子的时候已经验证过了，$f(x,x)=f(1,1)=1$，$f(3x,x)=f(3,1)=1$，$f(5x,3x)=f(5,3)=2 \dots$ 无解的情况，都等于零了，当然就成立了。

最后得出这个式子：

$$f(x,y)=\begin{cases}
    \log_2({\displaystyle\frac{x+y}{\gcd(x,y)}})-1,&\quad \log_2(\displaystyle\frac{x+y}{\gcd(x,y)}) \in \mathbb{N^*}\\
    0, &\quad \text{Otherwise}
\end{cases}$$

然后对题目的式子，就可以变形啦。

我们枚举对答案贡献的值 $k$，原式就变为：

$$ \sum_{k=1,d=2^{k+1}}^{d<2n}{k} \sum_{i \equiv 1(\bmod2)}^{d-1} \lfloor \displaystyle\frac{n}{\max(i,d-i)} \rfloor $$

把 $\max$ 去掉，

$$ \sum_{k=1,d=2^{k+1}}^{d<2n}{2k} \sum_{i = d/2+1,i \equiv 1(\bmod2)}^{d-1} \lfloor \displaystyle\frac{n}{i} \rfloor $$

这明显是一个数论分块，时间复杂度 $O(\sqrt{N}\log N)$。

其实还可以把 $k$ 塞到分块里面，达到 $O(\sqrt{N})$ 的复杂度。
不过既然能过了，就不用优化了！

还有，要开 unsigned long long。
```cpp
#include <bits/stdc++.h>
#define int unsigned long long
using namespace std;
int n;
int up[55];

void init() {
    up[0] = 1;
    for (int i = 1; i <= 54; i++) {
        up[i] = up[i - 1] * 2;
    }
}
int ans;
signed main() {
    cin >> n;
    init();
    for (int k = 1, d = up[2]; d <= 2 * n; d = up[++k + 1]) {
        int res = 0;
        for (int i = d / 2 + 1; i * i < n && i < n / i && i < d; i += 2) {
            res += n / i;
        }
        for (int i = max(1ull, n / (d - 1)); i * i <= n; i++) {
            int st = n / (i + 1) + 1;
            int en = min(d - 1, n / i);
            st = max(st, d / 2 + 1);
            if (st % 2 == 0) st++;
            if (en % 2 == 0) en--;
            if (st <= en) {
                res += ((en - st) / 2 + 1) * i; 
            }
        }
        ans += res * 2 * k;
    }
    cout << ans;
    return 0;
}
```
