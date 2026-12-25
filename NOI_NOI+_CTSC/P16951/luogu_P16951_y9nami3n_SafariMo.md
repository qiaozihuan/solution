Problem L

题目大意：给定序列 $a , b , c$，求对于任意 $1\sim n$ 的子集 $T$，$(\max_{u \in T}a_u)(\min_{v \in T}b_v)(\oplus_{w \in T} c_w)$ 最大值是多少，数据随机。

- 所以我们考虑枚举 $\max$，然后枚举 $\min$，线性基插入，可以证明大约 $\log$ 次线性基就满了，当然如果 $\max$ 时已经满了无需枚举。
- 时间复杂度瓶颈为排序，为 $O(n\log n) \sim \mathcal O(n)$。事实上开了 $4$ 倍时限。
