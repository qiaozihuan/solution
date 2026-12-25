神秘 $O(\sqrt[4]{2^w}+n\log w)-O(\sqrt[4]{2^w})$ 做法。

首先我们按位取反一下，令 $a_i \gets \neg a_i$。考虑拆贡献，对每一位求有多少区间使得区间内全是 $1$。于是得到一个暴力的 $O(nw)$ 做法。

考虑优化。一个直接的思路是对取出当前位得到的 $01$ 序列，我们对其按块长为 $B$ 分块，暴力 $O(2^B)$ 预处理块内每种情况的前后缀 $1$ 个数和全 $1$ 区间个数，$O(\frac{n}{B})$ 地合并相邻块信息。

现在问题在于取出这些序列还是 $O(nw)$ 的。考虑操作并行状物，可以发现相当于是给出了一个 $n\times w$ 的 $01$ 矩阵，我们要求其转置的 $w\times n$ 矩阵。而给出的矩阵按行压位，所以如果我们能得到按行压位的转置矩阵就能解决这个问题。

假设现在有一个 $k\times k$ 的按行压位 $01$ 矩阵，要求其转置后按行压位的 $01$ 矩阵，我们有一个 $O(\frac{k^2\log k}{w})$ 的算法。具体地，将矩阵均匀切成左上、右上、左下、右下四个子矩阵，对四个子矩阵分别递归转置，完成后交换左下和右上的矩阵，即得到整个矩阵的转置。复杂度 $T(k)=4T(\frac{k}{2})+O(\frac{k^2}{w})=O(\frac{k^2\log k}{w})$。

于是我们先 $O(2^B)$ 预处理信息，按块长为 $w$ 对序列分块，每块内 $O(w\log w)$ 地求出转置，对 $w$ 位都 $O(\frac{w}{B})$ 合并信息，总复杂度即为 $O(n(\log w+\frac{w}{B}))$，综合常数取 $B=\frac{w}{4}=16$ 较优，所得复杂度同开头。

但是发现过不去，sub 2 $n \le 3\times10^5$ 都跑了 300ms+。研究了一下迭代版的代码：

```cpp
for (int l = 1; l < W; l <<= 1)
    for (int i = 0; i < W; i += l << 1)
        for (int j = 0; j < W; j += l << 1)
            for (int k = 0; k < l; k ++)
            {
                ULL tmp = ((cur[i | k] >> (j | l)) ^ (cur[i | l | k] >> j)) & ((1ull << l) - 1);
                cur[i | k] ^= tmp << (j | l), cur[i | l | k] ^= tmp << j;
            }
```

震惊地发现最内层语句会被执行 $\frac{w(w-1)}{2}$ 次，也就是操作次数和暴力转置矩阵相同。这是因为前文算法的实际复杂度为 $T(k)=4T(\frac{k}{2})+O(k\frac{\max(k,w)}{w})$，在 $k\le w$ 时会退化到 $T(k)=O(k^2)$。

发现问题出在分治的叶子，那么考虑对其并行优化。具体地，我们调整算法顺序为先交换再递归，那么左上和右上的矩阵往下递归后操作是类似的，我们的按行压位正好可以并行执行。

从另一个角度理解，将代码中 `j` 的枚举放到最内层，发现可以 $O(1)$ 位运算优化掉这一循环。于是优化为：

```cpp
for (int l = 1; l < W; l <<= 1)
{
    ULL msk = (1ull << l) - 1;
    for (int j = l << 1; j < W; j <<= 1) msk |= msk << j;
    for (int i = 0; i < W; i += l << 1)
        for (int x = i, y = i | l, z = 0; z < l; x ++, y ++, z ++)
        {
            ULL tmp = ((cur[x] >> l) ^ cur[y]) & msk;
            cur[x] ^= tmp << l, cur[y] ^= tmp;
        }
}
```

此时再计算，内层语句执行次数为期望的 $w\log w$ 次。~~轻松跑到~~最优解 rk3。

::::info[main code & [submission](https://www.luogu.com.cn/record/282096577)]
```cpp
namespace READ
{
    constexpr int N = 10005;
	u64 g1, g2, tp[N];
	int l, r;
	void init(int &n)
	{
		int k; read(n, k), l = 1;
		for (int i = 1; i <= k; i ++) read(tp[i]);
	}
	u64 get()
	{
		if (l > r) read(l, r, g1, g2);
		return tp[l ++] * g1 + g2;
	}
}

void staring::mainSolve()
{
    constexpr int W = 64, L = 16;
    #define clz __builtin_clz
    #define ctz __builtin_ctz

    u8 val[1 << L]; val[0] = 0;
    for (int i = 1; i < 1 << L; i ++)
        val[i] = val[i >> 1] + ctz(i + 1);

    int n;
    READ::init(n);
    u64 len[W]{}, cur[W];
    u64 res = n * (n + 1ull) >> 1;
    for (int t = n >> 6; t; t --)
    {
        u64 msk = 0x00000000FFFFFFFFull;
        for (int i = 0; i < W; i ++) cur[i] = ~READ::get();
        for (int l = W >> 1; l; l >>= 1, msk ^= msk << l)
            for (int i = 0; i < W; i = (i + l + 1) & ~l)
            {
                u64 tmp = ((cur[i] >> l) ^ cur[i + l]) & msk;
                cur[i] ^= tmp << l, cur[i + l] ^= tmp;
            }
        for (int i = 0; i < W; i ++)
        {
            u32 x = cur[i] & ((1 << L) - 1);
            res += (len[i] * ctz(x + 1) + val[x]) << i;
            x + 1 == 1 << L ? len[i] += L : len[i] = clz(~(x << L));
            
            x = cur[i] >> L & ((1 << L) - 1);
            res += (len[i] * ctz(x + 1) + val[x]) << i;
            x + 1 == 1 << L ? len[i] += L : len[i] = clz(~(x << L));
            
            x = cur[i] >> L * 2 & ((1 << L) - 1);
            res += (len[i] * ctz(x + 1) + val[x]) << i;
            x + 1 == 1 << L ? len[i] += L : len[i] = clz(~(x << L));

            x = cur[i] >> L * 3 & ((1 << L) - 1);
            res += (len[i] * ctz(x + 1) + val[x]) << i;
            x + 1 == 1 << L ? len[i] += L : len[i] = clz(~(x << L));
        }
    }
    for (int t = n & (W - 1); t; t --)
    {
        u64 a = ~READ::get();
        for (int i = 0; i < W; i ++)
            a >> i & 1 ? res += ++len[i] << i : len[i] = 0;
    }
    write(-res);
}
```
::::
