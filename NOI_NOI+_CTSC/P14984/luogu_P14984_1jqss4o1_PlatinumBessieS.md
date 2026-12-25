~~找规律太困难了。~~

建议先做 [银组相似名称题目](https://www.luogu.com.cn/problem/P14977)。

如果你已经做过上面那道题了，那么你会发现，我们现在有两种选择：考虑编号连续的牛的移动，还是考虑最终位置的连续段的移动。通过对上面那道题的理解，可以看出第一种显然是难以考虑的，于是我们尝试进一步研究第二种移动的性质。首先，当 $l_2 > \left\lfloor\frac{t}{2}\right\rfloor$ 或 $r_2 > \left\lfloor\frac{t}{2}\right\rfloor$ 时，显然容易转化成 $l_2, r_2 \leq \left\lfloor\frac{t}{2}\right\rfloor$ 的情况。鉴于是找规律题，考虑模拟 $t = 10, l_2 = 1, r_2 = 4$ 的移动：

$$
\begin{aligned}
\texttt{0}&\hspace{0.5cm}\texttt{0} \\
\texttt{1}&\hspace{0.5cm}\texttt{0 \color{green}1} \\
\texttt{2}&\hspace{0.5cm}\texttt{{\color{yellow}1} 0 \color{green}2} \\
\\
\texttt{3}&\hspace{0.5cm}\texttt{0 {\color{red}1} \color{green}2 3} \\
\texttt{4}&\hspace{0.5cm}\texttt{{\color{red}1} 2 0 \color{green}3 4} \\
\\
\texttt{5}&\hspace{0.5cm}\texttt{2 0 \color{red}1 \color{green}3 4 5} \\
\texttt{6}&\hspace{0.5cm}\texttt{0 {\color{red}1 \color{yellow}3} 2 \color{green}4 5 6} \\
\texttt{7}&\hspace{0.5cm}\texttt{{\color{red}1 \color{yellow}3} 2 0 \color{green}4 5 6 7} \\
\\
\texttt{8}&\hspace{0.5cm}\texttt{{\color{red}3} 2 0 {\color{yellow}4} \color{red}1 \color{green}5 6 7 8} \\
\texttt{9}&\hspace{0.5cm}\texttt{2 0 {\color{yellow}4} \color{red}1 3 \color{green}5 6 7 8 9} \\
\texttt{10}&\hspace{0.5cm}\texttt{0 {\color{red}{\color{yellow}4} 1 3 \color{yellow}5} 2 \color{green}6 7 8 9 10} \\
\end{aligned}
$$

在上图中，绿色的牛即是可以被轻易确定的牛，同时，我们用空行将移动分割为很多轮。在每一轮中，我们持续地将 $[l_2, r_2]$ 向右上方移动，直到除了黄色的牛，即这一轮中可以确定的牛全部剔除后，原来 $[l_2, r_2]$ 中的数又组成了一个形如 $[0, {r_2}']$ 的连续段。我们发现，由于阈值 $\left\lfloor\frac{t}{2}\right\rfloor$ 的变化趋势，每两个时刻就会有一个新的牛加入 $\left\lfloor\frac{t}{2}\right\rfloor$ 个牛的循环移动，因此在 $[l_2, r_2]$ 中，每三个连续的牛中就必有一个会在此轮被确定，而且所有在此轮确定的牛的编号必然是连续的。发现了这个规律后，这题就做完了。根据这个规律，我们可以 $\mathcal{O}(1)$ 处理每一轮确定的牛并转移到下一轮，而我们只要将 $[l_1, r_1]$ 与这一轮确定的牛的编号的连续段求交即可计算这一轮对答案的贡献，我们就有了一个 $\mathcal{O}(Qc)$ 的做法，其中 $c$ 为轮数。同时，由这个规律我们还发现，每一轮我们都近似会确定 $\frac{1}{3}$ 的牛，因此 $c = \mathcal{O}(\log_{\frac{2}{3}}n)$，前面的做法是可以通过的。

~~确实和 P14977 一脉相传。~~
