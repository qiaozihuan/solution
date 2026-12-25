## [P17304 [ICPC 2026 Xi'an I] XOR and LCA](https://www.luogu.com.cn/problem/solution/P17304)
### 前言
这题题解区里写的是啥，我看不懂，那我只能自己写一篇了（总体思路差不多），大致上是对前几篇的结论的解释与理解。
### 正文
让我来解释下[ a_foolish_OIer 的题解](https://www.luogu.com.cn/article/c0xlwq78)中“统计子树大小即可”的原因。

假设有下面这棵树。
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/jmzuj93w.webp)

现在我们随机选取三个点 $x,u,v$ 使得 $x=lca(u,v)$，即红色部分。
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/nedx2qtb.webp)
此时，我们拿出 $x$ 节点，可以发现只有当 $u \oplus v$ 不在 $u$ 和 $v$ 的联通块内（蓝色部分）都可以使得 $x=lca(u,v)$ 成立，即满足条件。
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/m6rjglcu.webp)
::::info[证明（反证法）]
假设 $u \oplus v$ 在 $u$ 和 $v$ 的连通块内，如标记点 $y$：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/35rbofzk.webp)

我们把它变成根：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/sigci0xo.webp)

这显然 $lca(u,v)=y$ 与条件 $lca(u,v)=x$ 矛盾，因此得证。
::::

我们再看一看，如果 $u,v,x,u \oplus v$ 不满足条件会有什么情况：
1. $u,u \oplus v$ 在同一连通块内。
2. $v,u \oplus v$ 在同一连通块内。

::::warning[注意]{open}
题目要我们求的是 $\bigoplus_{0 \le u < v < 2^n}\operatorname{lca}_{u \oplus v}(u, v)$。

即 $\bigoplus_{0 \le u < v < 2^n} \operatorname x
$。

也就是说**当同一个 $x$ 出现两次时并不会对于答案造成影响**。
::::

接下来我们分析不满足的情况（令 $y=u \oplus v$）：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/q5rjsskv.webp)

此时可以看见这种情况是不满足的，但点对 $(u,y)$ 与 $(v,y)$ 同时不满足，也就是说**不满足的情况必定成对出现**，则不影响答案。

由此可以得到我们**只需统计子树大小找出奇数部分**即可完成此题。

### 最后
代码就不放了，挺短挺好些的，具体可参考[ a_foolish_OIer 的题解](https://www.luogu.com.cn/article/c0xlwq78)。
