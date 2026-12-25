我们充分发扬人类智慧：

令所有路径端点 $(a_i,b_i)$ 中 $\text{dfn}_{a_i}<\text{dfn}_{b_i}$（即 dfs 序），然后分别按 $\text{dfn}_{a_i}$，$\text{dfn}_{b_i}$ 和 $\text{dfn}_{a_i}+\text{dfn}_{b_i}$ 排序。

根据树上直觉，在每次排序后，答案中的两条路径肯定不会离的太远。

所以我们只取每条路径向后的 $200$ 条路径来计算答案，当 $k$ 较小时可以直接枚举。

这样速度慢得坠机，在 $n=k=2\times10^5$ 时都可以在 1.7s 内卡过。

[提交记录](https://www.luogu.com.cn/record/302244449)。

> 感谢 @[liucr](https://www.luogu.com.cn/user/540363) 和 @[CuteLord](https://www.luogu.com.cn/user/1114894) 的思路提供与协助。
>
> 有关 dfs 序排序的第三个条件，大致感性理解形如，取两端点深度的平均值，越近的越有概率靠一起（？）。
