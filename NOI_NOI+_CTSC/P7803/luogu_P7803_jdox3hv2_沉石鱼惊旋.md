# 题目思路

题目这个变化看上去是判断两个字符是否相同，相同选他否则选剩下的一个。但有个很深刻的事情是把字符分别设为 $1,2,3$。那么 $a \operatorname{cross} b$ 运算结果就是 $c\equiv 2a+2b\pmod 3$。模拟赛时一点没想到还可以这样变换。

交换律不难看出。设 $A$ 是一个运算过程，这个事情也告诉我们 $(a \operatorname{cross} A) \operatorname{cross} a=a \operatorname{cross} (A \operatorname{cross} a)=A$。因此在一个最后的表达式中，$S_A,S_B,S_C$ 不可能出现超过一次参与运算。

那么总状态只有 $9$ 类：

1. $S_A$；
1. $S_B$；
1. $S_C$；
1. $S_A\operatorname{cross} S_B$；
1. $S_A\operatorname{cross} S_C$；
1. $S_B\operatorname{cross} S_C$；
1. $(S_A \operatorname{cross} S_B)\operatorname{cross} S_C$；
1. $(S_B \operatorname{cross} S_C)\operatorname{cross} S_A$；
1. $(S_C \operatorname{cross} S_A)\operatorname{cross} S_B$。

我们要做的就是判断给定字符串有没有在这里出现过。可以直接存下这九种字符串的哈希值。再加一棵维护哈希值的线段树，支持区间推平和查询全局哈希。线段树维护一下当前覆盖的颜色，预处理出颜色连续段的哈希值。全局查询就是根节点的哈希值。

代码实现写的是单模随机 base。另外我在 Baekjoon 交这题交了三发改了两次模数才过？？？

# 代码链接

[洛谷 record 198170123](https://www.luogu.com.cn/record/198170123)

代码有 modint 有点长，附一份 qoj 链接。

<https://qoj.ac/submission/856620>
