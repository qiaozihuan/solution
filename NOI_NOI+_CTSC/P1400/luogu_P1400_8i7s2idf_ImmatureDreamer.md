我做过的难度最低紫题。

由于数值很大，直接枚举是不行的。考虑根据当前的解推一组另外的解，这样可以方便地拓展。

假设可以通过解 $(a,b,c)$ 推一组解 $(b,c,x)$。观察方程，$a,b,c$ 的地位没有差别。故考虑研究 $a,x$ 之间的数量关系，一个工具是韦达定理。

将等式化为关于 $a$ 的一元二次方程。

$$
\begin{aligned}
a^2+b^2+c^2&=k(ab+bc+ca)+1\\
a^2+b^2+c^2-k(ab+bc+ca)-1&=0\\
a^2-k(b+c)a+(b^2+c^2-kbc-1)&=0
\end{aligned}
$$

根据韦达定理：

$$
a_1+a_2=-\frac{B}{A}
$$

有之前的一个解 $a$，则 $x=k(b+c)-a$。

因此，我们可以推出的一组新解为 $(b,c,k(b+c)-a)$。根据这个关系，进行 BFS 就可以求出 $n$ 组解。

因为最多 $100$ 位，所以需要高精度。所以我用了 Python。

```python line-numbers
k, n = map(int, input().split())
roots = {0}
p = 0
que = [(1, k, k * (k + 1))]
while 1:
    a, b, c = que[p]
    if a < 0 or b < 0 or c < 0:
        break
    p += 1
    if a not in roots and b not in roots and c not in roots:
        print(a, b, c)
        roots.add(a)
        roots.add(b)
        roots.add(c)
        n = n - 1
        if n == 0:
            break
    que.append((b, c, k * (b + c) - a))
    que.append((a, c, k * (a + c) - b))
```
