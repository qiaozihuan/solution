神奇 trick。

如果 $\sum\limits_{i=1}^n a_i = w, \max\limits_{i-1}^k a_i \ge \left \lfloor \dfrac{w}{k} \right \rfloor $。

那么对每个质数维护一个堆，设 $w$ 为监视器 $x$ 的阈值，$s$ 为 $x$ 的质因子个数，然后每次如果闹鬼次数到达了 $\left \lfloor \dfrac{w}{s} \right \rfloor$，那么就暴力更新这个堆，并更新阈值。

考虑这么做为什么是对的，每次阈值都至少会变为原来的 $\dfrac{s-1}{s}$，所以复杂度是对的。

时间复杂度 $O(nk \log n \log V)$，$k$ 为质因子个数。
