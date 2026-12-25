标签：二分。建议评级：下位黄。

### 引理

如果对于四个正整数 $a,b,c,d$，有：

$$\dfrac{a}{b}<\dfrac{c}{d}$$

则：

$$\dfrac{a}{b}< \dfrac{a+c}{b+d}< \dfrac{c}{d}$$

### 证明

假设 $\dfrac{a}{b}< \dfrac{a+c}{b+d}$ 成立，则有：

$$\dfrac{a(b+d)}{b(b+d)}<\dfrac{b(a+c)}{b(b+d)}$$

$$ab+ad<ab+bc$$

$$ad<bc$$

$\because \dfrac{a}{b}<\dfrac{c}{d}$

$\therefore$ 假设成立

右半部分同理。

证毕。

---

显然有 $0<k<+ \infty $，不妨使用两个分数来表示左右部分：

$$\dfrac{0}{1}<k<\dfrac{1}{0}$$

然后按照引理，不断取两个分数的分子之和作为新的分子，两个分数的分母之和作为新的分母，判断 $k$ 是大于还是小于即可。

最好时间复杂度 $\Theta(\log_2 m)$，最坏 $\Theta(m)$。
