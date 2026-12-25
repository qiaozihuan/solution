临近 APIO，我终于想起来要补本题的 $O(T)$ 做法了。

由[我的原先的题解](https://www.luogu.com.cn/article/t29jqlqi)可知，我们能二分斜率，即寻找 $w\lfloor\frac{n+1}{x}\rfloor^2+w\lfloor\frac{n+1}{x}\rfloor-2n^2\geq 0$ 中 $x$ 的最大值和 $w\lfloor\frac{n+1}{x}\rfloor^2+w\lfloor\frac{n+1}{x}\rfloor-2n^2<0$ 中 $x$ 的最小值这两个值都算一遍。首先这两个最值肯定为相邻，我们可以只算最大值。

第一个式子可得 $\lfloor\frac{n+1}{x}\rfloor\geq\lceil\frac{\sqrt{\frac{8n^2}{w}+1}-1}{2}\rceil$。另右边的式子为 $d$，则 $\frac{n+1}{x}\geq d$，所以 $x\leq \frac{n+1}{d}$。由于 $x$ 为正整数，所以 $x$ 的最大值为 $\lfloor\frac{n+1}{d}\rfloor$。但需注意到当 $\lfloor\frac{n+1}{d}\rfloor=0$ 时，我们只能让 $x=1$。

如上，我们已经可以每次 $O(1)$ 算出答案了。可以评测一下我的 U669487，注意一下输入输出。
