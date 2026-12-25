首先看见这个“按位”异或的形式可以考虑拆位。具体的，就是：

$$\begin{aligned}
  \sum_{x\neq y}a_x\oplus_ia_y &= \sum_{x\neq y}\sum\limits_{j \in \mathbb{N}} \left(\left(\left\lfloor\frac{a_x}{b_i^j}\right\rfloor \bmod b_i\right) \oplus_{i+1} \left(\left\lfloor\frac{a_y}{b_i^j}\right\rfloor \bmod b_i\right)\right)b_i^j \\
                 &= \sum\limits_{j \in \mathbb{N}}\sum_{x\neq y} \left(\left(\left\lfloor\frac{a_x}{b_i^j}\right\rfloor \bmod b_i\right) \oplus_{i+1} \left(\left\lfloor\frac{a_y}{b_i^j}\right\rfloor \bmod b_i\right)\right)b_i^j \\
                 &= \sum\limits_{j \in \mathbb{N}}b_i^j\sum_{x\neq y} \left(\left(\left\lfloor\frac{a_x}{b_i^j}\right\rfloor \bmod b_i\right) \oplus_{i+1} \left(\left\lfloor\frac{a_y}{b_i^j}\right\rfloor \bmod b_i\right)\right)
\end{aligned}$$

令 $a'_x=\lfloor\frac{a_x}{b_i^j}\rfloor \bmod b_i$ 即可转化为子问题。

那么转化到最后会是什么样？由于 $b_k=2$，则 $a'_x\in\{0,1\}$，此时的答案就是 $cnt_0\times cnt_1$（$cnt_i=\sum [a_x=i]$）。

对于每个 $a_i$ 考虑这个过程：如果此时 $k>\frac{a_i}{2}$，则 $a_i$ 只可能变为一个小于 $2$ 的数和另一个数。然后不满足该条件的 $b_i$ 只有 $O(\log a_i)$ 个，于是可以猜测 $a_i$ 拆位后提供的贡献很少。

事实也确如此。注意到关键性质：$\forall x<a,2(a\bmod x)\le a$，也就是说，每过一个 $i$，$a$ 就会减少一半。那么如果 $b_i$ 均满足这个式子，$a$ 的最大贡献 $f(a)=1+f(\frac{a}{2})=O(\log a)$。如果 $b_i$ 不满足这个情况，那么也有 $f(a)=\lfloor\log_{b_i} a\rfloor f(b_i)+\lfloor f(\dfrac{a}{b_i^{\lfloor\log_{b_i} a\rfloor}})\rfloor$，归纳也可得 $f(a)=O(\log a)$。

具体实现上，可以二分查找下一个有效的 $b_i$。时间复杂度 $O((n+q)\log k\log V)$。
