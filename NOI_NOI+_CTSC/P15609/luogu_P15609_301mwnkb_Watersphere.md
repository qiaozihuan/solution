首先有一个 $O(T)$ 的 DP，也就是设 $f_i$ 表示 $V=i$ 时候的答案，初始对于 $i \le T,f_i$ 全为 $0$。然后正着扫，有转移如下：

$$
f_{i-w_j}=\max(f_{i-w_j},f_i+v_j)
$$

最后答案为 $f_{max}$。

然后观察到只有在 $[T-w_{max}+1,T]$ 内的才有用，不妨设为 $[L,R]$，那我肯定是初始一直拿 $w$ 直到 $L<w_{max}$，现在就有 $L\le R < 2w_{max}$。

现在我们只用维护 $[0,2w_{max}-1]$ 内的 $f$，不妨设为 $[lp,rp]$，注意从这里往后 $lp$ 代表的意义一直是下标 $0$，$rp$ 则代表下标 $rp-lp$，再维护一个初始值 $sum$ 方便计算。

- $2w_i \le rp-lp+1$

  $$
  \forall j \in [lp,lp+w_i-1],f_{j+w_i}=\max(f_{j+w_i},f_j-v_i)
  $$
  $$
  lp \leftarrow lp+w_i,sum \leftarrow sum+v_i
  $$

- $2w_i > rp-lp+1$

  $$
  \forall j \in [lp,rp-w_i],f_j=\max(f_j,f_{j+w_i}+v_i)
  $$
  $$
  rp \leftarrow lp+w_i-1
  $$

最后答案为 $f_{max}+sum$，总复杂度 $O(N+w_{max})$。
