根据期望的线性性质，我们只需要知道每个点最后有 tag 的**概率**就行了。

记录每个节点 $u$ 的 $[L_u,R_u]$ 代表管辖区间，下面设 $u$ 的父亲叫 $p$，兄弟叫 $v$，$\textbf Q(x)=1+2+\cdots+x=\frac12x(x+1)$。我们讨论覆盖的区间与树上该节点附近区间的关系的所有可能的情况：

1. 跟父亲无关，方案数 $W_1=\textbf Q(L_p-1)+\textbf Q(n-R_p)$；
2. 覆盖父亲，方案数 $W_2=L_p(n-R_p+1)$；
3. 覆盖自己但是并不覆盖父亲，方案数 $W_3=L_u(n-R_u+1)-L_p(n-R_p+1)$；
4. 跟自己无关，跟兄弟有关：
   - $u$ 是左儿子：方案数 $W_4=\textbf Q(n-L_v+1)-\textbf Q(n-R_v)$；
   - $u$ 是右儿子：方案数 $W_4=\textbf Q(R_v)-\textbf Q(L_v-1)$；
5. 进入了自己：$W_5=(L_u-1)(R_u-L_u)+(n-R_u)(R_u-L_u)+\textbf Q(R_u-L_u+1)-1$。

设 $F(i,0/1/2)$ 表示现在的时刻为 $i$，状态是（祖先到自己无标记 或 仅祖先有标记 或 自己有标记）。那么有转移：
$$
\small\begin{aligned}
&F(i,0)=&(W_1+W_4+W_5)F(i-1,0)&+&W_5F(i-1,1)&+&W_5F(i-1,2)\\
&F(i,1)=&W_2F(i-1,0)&+&(W_1+W_2)F(i-1,1)&+&0F(i-1,2)\\
&F(i,2)=&W_3F(i-1,0)&+&(W_3+W_4)F(i-1,1)&+&(W_1+W_2+W_3+W_4)F(i-1,2)\\
\end{aligned}
$$
直接做是 $\Theta(nkB^2)$（其中 $B=3$）的，过不了。显然的优化是写成矩阵形式：
$$
\begin{bmatrix}F(i,0)\\F(i,1)\\F(i,2)\end{bmatrix}=\begin{bmatrix}W_1+W_4+W_5&W_5&W_5\\W_2&W_1+W_2&0\\W_3&W_3+W_4&W_1+W_2+W_3+W_4\end{bmatrix}\begin{bmatrix}F(i-1,0)\\F(i-1,1)\\F(i-1,2)\end{bmatrix}
$$
我们把 $3\times 3$ 的转移矩阵 $A$ 进行 $n$ 次幂，则需要求的概率即为 $\dfrac{(A^k)_{2,0}}{\textbf Q(n)^k}$。把所有概率加起来就好了。

复杂度 $\Theta(nB^3\log k)$，跑得飞快，$600\ \mathrm{ms}$。一遍过，好耶！
