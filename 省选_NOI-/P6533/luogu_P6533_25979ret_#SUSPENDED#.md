### 解题思路
正难则反，考虑背包计算购买彩色画人数不超过 $c$ 时的方案数，且（由于其组合意义）可以将任意一个人当作最后一个人处理，因此考虑退背包处理修改

令 $f$ 为考虑当前人前的 dp 数组，$g$ 为考虑当前人后的 dp 数组，$a$ 和 $b$ 为当前人的两个参数，则可以注意到做背包时有：
$$
g_i= \begin{cases}
f_i \times b & i=0\\
f_i \times b +f_{i-1} \times a & \textup{\textmd otherwise}
\end{cases}
$$
注意到可以逆推，即有：
$$
f_i= \begin{cases}
g_i \times b^{-1} & i=0\\
(g_i-f_{i-1} \times a) \times b^{-1} & \textup{\textmd otherwise}
\end{cases}
$$
其中 $b^{-1}$ 为 $b$ 的逆元

注意到计算 $f_i$ 时只使用了 $f_{i-1}$ 的值，所以可以递推地根据 $g$ 计算 $f$。

修改时根据 $g$ 逆推 $f$ 再顺推 $g'$ 即可。
