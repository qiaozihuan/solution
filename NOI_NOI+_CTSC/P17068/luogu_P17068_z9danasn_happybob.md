神秘题。

先假装双方都确定好了顺序，依次打对面的 $1$ 到 $n$，对于 HP 和 ATK 序列 $a_1,a_2,\cdots,a_n$ 和 $b_1,b_2,\cdots,b_n$，计算 $f=\sum \limits_{i=1}^n b_i\left(\sum \limits_{j=1}^i a_j \right)$，我们声称双方的 $f$ 较大的那个必然获胜，若双方 $f$ 相同则平局。我们接下来证明这一结论正确性：

对于任意博弈过程，令 $t$ 表示当前时刻，$x(t)$ 表示甲方在 $t$ 时刻及其之前受到的总伤害，$y(t)$ 表示乙方在 $t$ 时刻及其之前受到的总伤害，$w(s)$ 表示甲方受到总共 $s$ 点伤害后的攻击力，$v(s)$ 同理表示乙方对应值。$g(t) = \displaystyle \int_{0}^{x(t)} w(s)ds$ 以及 $h(t)=\displaystyle \int_{0}^{y(t)} v(s)ds$。我们声称游戏结束前对于任意 $t$ 均有 $g(t)=h(t)$，从而 $f$ 较大的一方获胜。现在考虑证明游戏结束前任意 $t$ 均有 $g(t)=h(t)$。考虑 $x(t)$ 关于 $t$ 求导 $\dfrac{dx}{dt} = v(y(t))$，那么 $g(t)$ 关于 $t$ 求导 $\dfrac{dg}{dt}=w(x(t))v(y(t))$。而 $y(t)$ 关于 $t$ 求导 $\dfrac{dy}{dt}=w(x(t))$，那么就有 $h(t)$ 关于 $t$ 求导 $\dfrac{dh}{dt}=v(y(t))w(x(t))=\dfrac{dg}{dt}$，且有 $g(0)=h(0)=0$，从而 $g,h$ 相等。

而 $f_a=\displaystyle \int_{0}^{h_a} w(s)ds$ 以及 $f_b = \displaystyle \int_{0}^{h_b} v(s)ds$ 即两者的 $f$ 对应的即为双方的阈值，若 $g$ 随着 $t$ 增长先到达 $f_a$，那么意味着甲被完全击败而乙获胜，反之亦然。其中 $h_a,h_b$ 分别对应双方的总 HP。$\square$

还需要找到一个排列最小化对方的 $f$ 值，邻项交换排序即可，式子写出来是按照 $\dfrac{b}{a}$ 从大到小排序。
