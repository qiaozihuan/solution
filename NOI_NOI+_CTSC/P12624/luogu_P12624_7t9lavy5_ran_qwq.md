这个题 800 吧。

显然 AI 会交换 $h_i-a_i$ 差最大的，如果没有 $h_i\ge a_i$ 就不交换。

记 $c_i=\begin{cases}h_i-a_i,&h_i\ge a_i\\k(h_i-a_i),&h_i<a_i\end{cases}$，$d_i=(k+1)(h_i-a_i)$。$[l,r]$ 合法等价于 $(\sum\limits_{i=l}^rc_i)-\max(0,\max\limits_{i=l}^rd_i)\ge 0$。

建笛卡尔树，枚举 $d$ 最大值 $d_u$，再枚举 $r$。设 $c$ 的前缀和为 $s$，则 $s_r\ge s_{l-1}+d_u$，就是一个离线二维数点的形式，最后跑一遍树状数组。

但如果笛卡尔树是一条向右的链就复杂度就假了，可以启发式合并，如果左边数少就枚举左端点，右边数少就枚举右端点。

时间复杂度 $O(n\log^2n)$。[这是代码。](https://www.luogu.com.cn/paste/vsyn9c0e)
