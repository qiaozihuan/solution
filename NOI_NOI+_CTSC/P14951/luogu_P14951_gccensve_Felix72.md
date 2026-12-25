先钦定第一个序列为 $[1, n]$ 中的所有数字，不难发现如果能构造出一个长度为 $2n$ 的序列，满足 $[1, n]$ 中的每个元素 $x$ 刚好出现 $2$ 次且距离为 $x$，则原题构造完成。

已知 $n = 4k$ 或 $n = 4k + 1$ 时有解（其余情况不可能均分成和相等的两部分），给出其可视化 skolem 配对如下。

![](https://cdn.luogu.com.cn/upload/image_hosting/9w11iz8t.png)

另外，之前我本来觉得这题赛时不应该有人类能做出来。但是 [I'm wrong. Here's why.](https://www.luogu.com.cn/problem/P7510)

麻烦出题人下次不要出论文题了。
