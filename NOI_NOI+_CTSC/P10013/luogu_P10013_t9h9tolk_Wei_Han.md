> 给定一棵树，给定权值数组 $b$，定义树的拓扑序为 $a$，对于一个点 $u$，其答案为所有可能 $a$ 的 $\sum b_{a_u}$，求所有点的答案。
> 
> $1 \le n \le 5\times 10^3$。

树的拓扑序计数，我怎么又忘了。

先给出结论，对于一个 $n$ 个点的树，其拓扑序数量为：

$$\frac{n!}{\prod siz_u}$$

考虑证明，设 $f_u$ 表示以 $u$ 为根的子树内拓扑序数量，则每次合并儿子是等价于将 $siz_u - 1$ 个点分配到若干集合当中，即：

$$\binom{siz_u-1}{siz_{v_1},siz_{v_2},\dots,siz_{v_k}} = \frac{(siz_u-1)!}{\prod_v siz_v!}$$

其中 $v$ 表示儿子，得到的式子就是组合数相消得到的。

然后除了根节点，每一个点对答案的贡献是 $\frac{(siz_v-1)!}{siz_v!} = \frac{1}{siz_v}$，那么把他们并起来，就是 $\frac{(n-1)!}{\prod \limits_{u\neq 1} siz_u}$，为了好看，把根节点拼上去，就得到了上式。

然后回到原题，考虑 dp，设 $f_{u,i}$ 表示以 $u$ 为根的子树还没走，$u$ 的拓扑序为 $i$ 的方案数，每次枚举 $u$ 的一个儿子 $v$ 转移：

$$f_{v,i} = \sum \limits_{j=1}^{i-1} f_{u,j} \binom{n-siz_u-j}{siz_u-siz_v-1} \frac{(siz_u-siz_v)!}{\prod \limits_{x \in t(u)-t(v)} siz_x}$$

组合数的系数是考虑 $u$ 子树外已经选完了，$v$ 子树内没选，选 $v$ 的兄弟子树的方案数，后面部分是对这 $siz_u - siz_v$ 个点的树的拓扑序计数，注意转移时扣掉 $v$ 子树需要修改 $u$ 的 $siz$。

预处理 $\prod siz_u$ 并前缀和优化可以做到 $O(1)$ 转移，复杂度 $O(n^2)$。

统计答案时，要考虑子树内的填数方法，即 $ans_u = \sum \limits_{i=1}^n b_i f_{u,i} \binom{n-i}{siz_u-1} \frac{siz_v!}{\prod \limits_{v \in t(u)} siz_v}$。

[Submission](https://www.luogu.com.cn/record/231683346)
