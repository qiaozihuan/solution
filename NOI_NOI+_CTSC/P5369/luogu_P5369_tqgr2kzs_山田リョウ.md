## [「PKUSC2018」最大前缀和](https://www.luogu.com.cn/problem/P5369)

### 题意：

求一个序列 $a$ 任意排列的最大前缀和之和。

$1\leq |a|\leq 20$。

### 题解：

首先为了防止计重，当有多个前缀和同时为最大时，我们钦定选择最靠前的。

设 $b$ 为 $a$ 的某个排列，$s$ 是 $b$ 的前缀和。那 $s_i$ 最大当且仅当 $(\forall x\in [2,i]\cap\mathbb{Z})(s_i-s_{x-1}>0)\land(\forall x\in(i,n]\cap\mathbb{Z})(s_x-s_i\leq0)$，即 $b_{\{2,i\}}$ 后缀和全正，$b_{\{i+1,n\}}$ 前缀和全非正。

因此维护 $f_s$ 为点集为 $s$ 且前缀和全非正的排列数，$g_s$ 为点集为 $s$ 且后缀和全正的排列数，$f$ 枚举排列最后一位、$g$ 枚举排列第一位，递推维护即可。最后枚举 $b_1$ 再枚举 $b_{\{2,i\}}$ 更新答案即可，时间复杂度 $O(n2^n)$。 

[code.](https://paste.ubuntu.com/p/CRBm26prXv/)
