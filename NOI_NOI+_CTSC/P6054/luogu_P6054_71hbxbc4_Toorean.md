> $n$ 个选手，$m$ 套题，每套题有 $p$ 道题。第 $i$ 个选手答对第 $j$ 套题的第 $k$ 题的概率为 $f_{i,j,k}$，答对第 $k$ 题的奖励为 $c_k$，只要答错题就停止答题。给第 $i$ 个选手分配第 $u_i$ 套题，满足给出若干条 $(i,j,k)$ 表示 $u_i-u_j\ge k$ 的限制。最小化期望奖励和。

设 $F_{i,j}$ 为离散变量，表示第 $i$ 个选手选第 $j$ 套题。

考虑 [P3227](https://www.luogu.com.cn/problem/P3227) 的切糕模型。连边：

1. $S\stackrel{+\infty}{\longrightarrow}F_{i,1}$。
2. $F_{i,j}\stackrel{v_{i,j}}{\longrightarrow}F_{i,j+1}$，对于 $i\in[1,m]$，其中 $v_{i,j}$ 表示第 $i$ 个人做第 $j$ 套题的期望奖励。
3. $F_{i,j+1}\stackrel{v_{i,j}}{\longrightarrow} F_{i,j}$，对于 $i\in[1,m]$。这一连边保证这一条链上只有一个边被割。
4. $F_{i,m+1}\stackrel{\infty}{\longrightarrow} T$。

接下来考虑限制 $(i,j,k)$。即 $u_i\ge u_j+k$。也就是不得出现 $u_i<u_j+k$，连 $F_{j,t}\stackrel{j}{\longrightarrow}F_{j,t+k}$。注意，若 $t+k>m+1$，需要取 $\min$，这样防止了最后的无限制的情况（如果前面写了 3. 的连边，这里可以不连）。

> 为啥是 $F_{j,t}$ 向 $F_{i,t+k}$ 连边？
>
> 注意，最小割中权 $+\infty$ 的边实际上表示一种「蕴含关系」。即 $i\stackrel{+\infty}{\longrightarrow}j$ 表示的是，若 $i\in S\implies j\in S$。在上式中，若 $u_i\ge u_j+k$，则对于所有 $t$，若割 $F_{j,t}$，必然存在 $t'\ge t+k$，使得 $F_{i,t'}$ 被割，显然 $F_{i,t+k}$ 也被割。而反过来显然无法如此约束。
