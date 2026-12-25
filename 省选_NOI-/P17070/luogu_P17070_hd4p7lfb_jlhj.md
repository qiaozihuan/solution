## 前言
纯数学题

赛时看到很多小队都做出来了，当年场上也有很多队都是打表再高斯消元出的。赛后去学了 Pell 方程，这里给一个不用打表的做法。

## 具体思路
已知三角形三边长 $t-1,t,t+1$，故根据海伦公式，这个三角形的半周长为：

$$s=\frac{3t}{2}$$

设面积为 $S$，然后将半周长带入海伦公式，可得：

$$
\begin{aligned}
S &= \sqrt{s(s-a)(s-b)(s-c)} \\
&= \sqrt{\frac{3t}{2}\cdot\biggl[\frac{3t}{2}- (t - 1)\biggr]\cdot\biggl(\frac{3t}{2}-t\biggr)\cdot\biggl[\frac{3t}{2}-(t+1)\biggr]} \\
&= \sqrt{\frac{3t}{2}\cdot\biggl(\frac{t}{2}+1\biggr)\cdot\frac{t}{2}\cdot\biggl(\frac{t}{2}-1\biggr)}\\
&= \frac{t}{4}\sqrt{3(t^2-4)}
\end{aligned}
$$

因为 $S\in\mathbb{Z}^+$，故根号内必须为完全平方数，则有：

$$3(t^2-4)=k^2\qquad(k\in\mathbb{Z}^+)$$

化简得：

$$k^2-3t^2 = -12$$

容易发现这是一个 [Pell 方程](https://oi-wiki.org/math/number-theory/pell-equation/)。

::::info[最小非退化解]
首先发现 $t=2$ 时，$S=0$，此时退化，应当舍去。然后枚举得到最小整数解 $(k_0,t_0)=(6,4)$。
::::

::::info[通解]
如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/b1umgh6s.png)

对于 Pell 方程 $x^2-Dy^2=N$，若 $(x_0,y_0)$ 是其一组解，并且 $(u,v)$ 是其基本解，则有：

$x_0+y_0\sqrt{D}(u+v\sqrt{D})^m=x_m+y_m\sqrt{D}$

因为 $D=3$，所以方程 $u^2-3v^2=1$ 的基本解为 $2,1$。

设 $(k_i,t_i)$ 为当前解，则带入下一个解 $(k_{i+1},t_{i+1})$ 可得：

$$2(k_i+3t_i)+ \sqrt{3}(k_i+2t_i)$$

由此可得解的递推关系：

$$\begin{cases} k_{i+1}=2k_i+3t_i\\t_{i+1}=k_i+2t_i\end{cases}$$
::::

::::info[递推式导出]
因为 $r^2-4r+1=0$ 的两根是 $2\pm\sqrt{3}$，由线性递推数列的特征根性质，$t_i$ 满足齐次线性递推，故有：

$$t_{m+2}=4t_{m+1}-t_m$$

得到初值为 $4,14$。
::::

## 算法实现
因为 Python 自带高精，此处使用 Python 代码。

首先递推生成所有 $t\le10^{30}$ 的值，再用 `bisect_left` 找到第一个 $\ge n$ 的位置，输出其对应值。

## 代码
```python
import sys
from bisect import bisect_left

def gen(lim=10**30):
    a = [4, 14]
    while a[-1] <= lim:
        a.append(4*a[-1] - a[-2])
    return a

def main():
    it = iter(sys.stdin.read().split())
    T = int(next(it))
    qs = [int(next(it)) for _ in range(T)]
    seq = gen()
    out = '\n'.join(str(seq[bisect_left(seq, n)]) for n in qs)
    sys.stdout.write(out)

if __name__ == '__main__':
    main()
```
## 时间复杂度分析
观察递推式，发现其成指数级增长，只需大约 $50$ 项就会覆盖 $10^{30}$ 的查询上限，如下图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/gsc82u5b.png)

设 $L$ 为预处理生成的合法 $t$ 序列长度，二分查找的时间复杂度是 $O(\log L)$，总时间复杂度是 $O(T\log L + L)$。
