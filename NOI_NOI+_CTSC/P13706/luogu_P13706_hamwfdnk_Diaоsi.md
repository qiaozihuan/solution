[[NWERC 2023] Galaxy Quest](https://www.luogu.com.cn/problem/P13706)

先求解单个询问。对于路径 $e_1e_2\dots e_m$，假设在这条路径的第 $i$ 条边（长度为 $d_i$）花费 $x_i$ 的时间进行加/减速，根据高中物理可以求出通过这条路径的时间为 $2x_i+\dfrac{d_i-x_i^2}{x_i}=x_i+\dfrac{d_i}{x_i}$。为保证合法（终点速度为零）需满足 $x_i\leq \sqrt{d_i}$。问题被转化为

$$
\begin{aligned}

\min\quad &\sum_{i=1}^m 2x_i\\

\text{s.t.}\quad &\sum_{i=1}^m x_i + \dfrac{d_i}{x_i}\leq t.
\end{aligned}
$$

由于下面的限制是越松越好，所以可以取等号。使用拉格朗日乘数法求解这个最优化问题，设

$$
f(x_1,x_2,\dots,x_m)=\sum_{i=1}^m2x_i,\quad g(x_1,x_2,\dots,x_m)=\left(\sum_{i=1}^m x_i + \dfrac{d_i}{x_i}\right)- t.
$$

需要满足两个限制：$\nabla f=\lambda \nabla g$ 并且 $g(x_1,x_2,\dots,x_m) = 0$。根据第一个限制列出方程

$$
\dfrac{\partial}{\partial x_i} f =\lambda \dfrac{\partial}{\partial x_i} g \Rightarrow2=\lambda\left(1-\dfrac{d_i}{x_i^2}\right)\Rightarrow x_i=\sqrt{\dfrac{\lambda}{\lambda-2}}\sqrt{d_i}\,.
$$

令 $c=\sqrt{\dfrac{\lambda}{\lambda-2}}$，发现对于每个 $x_i$，其最优取值都形如 $c\sqrt{d_i}$。此时第二个限制等价于

$$
\left(c+\dfrac{1}{c}\right)\sum_{i=1}^m\sqrt{d_i}=t,
$$

$c$ 有解当且仅当 $\tfrac{t}{\sum_{i=1}^m\sqrt{d_i}}\geq 2$，并且一定有一个根满足 $c\leq 1$。根据 $c+\dfrac{1}{c}$ 的函数性质，最小化 $\sum_{i=1}^m\sqrt{d_i}$ 就能最小化 $c$，同时也使得 $\sum_{i=1}^m 2x_i=2c\sum_{i=1}^m\sqrt{d_i}$ 最小。

于是得到最终算法：对每条边以 $\sqrt{d_i}$ 为边权建图后跑单源最短路。对于每个询问，$\mathcal{O}(1)$ 求解二次方程（或判断无解）得到 $c$ 后回答。

时间复杂度 $\mathcal{O}(m\log n + q)$，代码不给。
