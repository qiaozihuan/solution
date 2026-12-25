这道题看第一眼的时候很容易想到枚举。但是，看到“每个数最多有 $100$ 位”的时候就会发现，这道题肯定不能用枚举。

首先，当 $(a,b,c)$ 有解，根据该方程的特性，则可以拓展出一组 $(b,c,x)$ 的解， $x$ 为我们要推导出来。

此后我们可以通过化简方程变为 $AX^2+BX+C=0$ 来找规律，过程如下：
$$
\begin{aligned}
a^2+b^2+c^2&=k(ab+bc+ca)+1\\
a^2+b^2+c^2-1&=k(ab+bc+ca)\\
a^2+b^2+c^2-1&=kab+kbc+kca\\
a^2+b^2+c^2-1-kab-kbc-kca&=0\\
a^2-(kab+kca)+(b^2+c^2-kbc+1)&=0\\
a^2-k(b+c)a+(b^2+c^2-kbc+1)&=0
\end{aligned}
$$
可发现，其中：$X=a,A=1,B=-k(b+c),C=b^2+c^2-kbc+1$。

简化后，通过韦达定理：
$$
x_1+x_2=-\frac{b}{a}\\
$$
可得：
$$
a_1+a_2=k(b+c)\\
$$
则：$x=k(b+c)−a$。

所以，当 $(a,b,c)$ 有解，则可以拓展出 $(b,c,k(b+c)−a)$ 的解。同理还可以拓展出 $(a,c,k(a+c)−b)$ 的解。

通过上面的思路，则可以知道这道题可以用宽度优先搜索，并使用集合来判重，使用 $O(n\log n)$ 的时间复杂度即可完成此题。

又因这道题需要高精度，使用 C++ 实现比较麻烦，所以这里使用 Python 实现。

代码如下：
```Python
k, n = map(int,input().split())
f = {0}
h = 0
q = [(1, k, k*(k+1))]
while 1:
    a, b, c = q[h]
    if a < 0 or b < 0 or c < 0:
        break
    h += 1
    if a not in f and b not in f and c not in f:
            print(a, b ,c)
            f.add(a)
            f.add(b)
            f.add(c)
            n = n - 1
            if n == 0 :
                break
    q.append((b, c, k * (b + c) - a))
    q.append((a, c, k * (a + c) - b))
```

希望这篇题解对你有帮助~
