这是一道矩阵乘法题，题解区里面居然没有一篇题解写出了矩阵到底长什么样！

为了让变量名不重复，用 $c_i$ 表示题面中的 $A_i$。题面关于 $c_i$ 的大小说的非常不清楚，其实可以认为操作过程中 $c_i-1\geqslant 2$，也就是说可以完全忽略 $c_1,c_0$。

---

### $a=0$

容易想到用矩阵来维护 $f$。
$$
\begin{bmatrix}
1&b\\
0&1
\end{bmatrix}
\begin{bmatrix}
f_i\\
1
\end{bmatrix}=
\begin{bmatrix}
f_{i+1}\\
1
\end{bmatrix}
$$
考虑题目如果求 $\sum_{l<i<r}f_{c_i}$ 怎么做，注意到矩阵乘法其实有分配律，所以可以用线段树维护一个区间的矩阵和，那么答案就是 $(l,r)$ 的矩阵和。

区间加法就是给对应区间左乘一个转移矩阵，区间减法就是给对应区间右乘一个转移矩阵的逆矩阵，转移矩阵：
$$
\begin{bmatrix}
1&-b\\
0&1
\end{bmatrix}
$$
我们再把做法推广到 $\sum_{l<i<r}f_{c_{i-1}}f_{c_{i+1}}$。有了乘法就需要维护这个乘法了。对于两个列向量 $u,v$，我们想要获得 $u_1v_1$ 的值，直接乘起来显然不对。我们可以**转置** $v$，然后 $uv$ 相乘得到的矩阵的第一行第一列就是我们想要的 $u_1v_1$（实际上我们可以通过这个方法获得任意 $u_iv_j$ 的值）。

于是我们转置积的右侧部分。转置还有一个好处，原本直接乘起来就会出现转移矩阵需要乘在中间的情况，而转置后维护 $f_{c_{i+1}}$ 就变成了右乘转移矩阵，具体的：
$$
\left(\begin{bmatrix}
1&b\\
0&1
\end{bmatrix}\right)^i
\begin{bmatrix}
f_i\\
1
\end{bmatrix}
\begin{bmatrix}
f_i\\
1
\end{bmatrix}^T
\left(\begin{bmatrix}
1&b\\
0&1
\end{bmatrix}^T\right)^j
$$
线段树的 tag 维护左乘了多少了转移矩阵，右乘了多少转移矩阵即可。询问就是区间求和。

$\sum_{l<i<r}f_{c_{i-1}-1}f_{c_{i+1}+1}$ 其实是类似的，只要修改一下初始值即可。

&nbsp;

### $a>0$

类似的容易写出转移：
$$
\begin{bmatrix}
0&1&0\\
a&1&b\\
0&0&1
\end{bmatrix}
\begin{bmatrix}
f_{i-1}\\
f_i\\
1
\end{bmatrix}=
\begin{bmatrix}
f_i\\
f_{i+1}\\
1
\end{bmatrix}
$$
逆矩阵：
$$
\begin{bmatrix}
-\frac1a&\frac1a&-\frac ba\\
1&0&0\\
0&0&1
\end{bmatrix}
$$
线段树维护：
$$
\left(\begin{bmatrix}
0&1&0\\
a&1&b\\
0&0&1
\end{bmatrix}\right)^i
\begin{bmatrix}
f_{i-1}\\
f_i\\
1
\end{bmatrix}
\begin{bmatrix}
f_{i-1}\\
f_i\\
1
\end{bmatrix}^T
\left(\begin{bmatrix}
0&1&0\\
a&1&b\\
0&0&1
\end{bmatrix}^T\right)^j
$$
其实与 $a=0$ 是类似的。

---

需要预处理转移矩阵的 $i$ 次方的值，不然可能会超时。

建议手推一下转移矩阵 & 逆矩阵，不要直接抄。
