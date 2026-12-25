题意：给定三个 $n$ 长度的字符串，求他们本质不同的公共子序列的数量。$n\le150$。

解：考虑子序列自动机 + dp。记三个字符串是 $a,b,c$，三个转移函数是 $\delta_a,\delta_b,\delta_c$。设 $\mathrm{dp}_{i,j,k}$ 表示 $a_i=b_j=c_k$ 且选了这一字符的第一次出现的子序列数量（比如给定 $a=b=\texttt{abc},c=\texttt{abb}$，那么 $\texttt{ab}$ 不计入 $\mathrm{dp}_{2,2,3}$ 而计入 $\mathrm{dp}_{2,2,2}$），那么状态与状态之间所表示的子序列两两不重复。对于字符 $x$，当 $\delta_a(i,x),\delta_b(j,x),\delta_c(k,x)$ 同时存在时，$(i,j,k)$ 所代表的字符均可以加上 $x$ 记到 $(\delta_a(i,x),\delta_b(j,x),\delta_c(k,x))$，从而 $\mathrm{dp}_{i,j,k}\to\mathrm{dp}_{\delta_a(i,x),\delta_b(j,x),\delta_c(k,x)}$。$\Omicron(n^3|\Sigma|)$。
