比 E 难，*2000

题目要求 $ \gcd^k $，显然求法是求出 $ \gcd=i $ 的个数。记 $ g_i $ 表示需要统计的 $ \gcd $ 中 $ =i $ 的个数，答案为 $ \displaystyle\sum_{i=1}^ni^kg_i $。套路的求 $ i\mid\gcd $ 的个数 $ f_i $，然后使用莫反获得 $ g $，这一步不过多阐述。

$$ f_d=\sum_{i=1}^n\sum_{j=1}^i[d\mid\gcd(j,j\oplus i)] $$

设 $ x=j\oplus i $，有 $ 1\leq j \leq i \leq n $，即 $ 1\leq j\leq (j\oplus x)\leq n $。

$$ f_d=\sum_{i=1}^n\sum_{j}^{}[d\mid\gcd(i,i\oplus j)][1\leq i \leq (i\oplus j)\leq n] $$

$$ f_d=\sum_{i=1}^n\sum_{j}^{}[d\mid i][d\mid (i\oplus j)][1\leq i \leq (i\oplus j)\leq n] $$

由于整除限制，倘如单次做到 $ O(c\times\frac{n}{d}) $，有时间复杂度 $ O(cn\ln n) $，可以接受，故考虑枚举每一个 $ d\mid i $，求有多少个 $ j $ 满足 $ 1\leq i\leq (i\oplus j)\leq n $，发现 $ j $ 的上界为 $ 2n $，考虑将他们都插入 Trie 中，每次查询在 Trie 上询问即可。

考虑具体如何实现，由 $ i\leq (i\oplus j) $ 可知，合法的 $ j $ 一定存在一段前导 0，接着的在下一位上，$ i $ 的二进制位为 $ 0 $，而 $ j $ 为 $ 1 $，所以可以枚举前缀 $ 0 $ 个数，目前常数 $ c=\log V $。

继续处理条件 $ (i\oplus j)\leq n $，而这在 Trie 树上是一个常见的套路，不过多赘述，发现此时常数 $ c=\log^2 V $，似乎过不去，笔者赛时并未尝试实现。

继续考虑分析性质，发现在大多数时候，满足第一条限制后，$ (i\oplus j)\leq n $ 都是成立的，更具体一点，只存在至多一个枚举位，使得 $ (i\oplus j) $ 并不对于所有 $ i\leq (i\oplus j) $ 的 $ j $ 成立，所以复杂度降为 $ c=\log V $。

整体时间复杂度 $ O(n \ln n \log V) $，足以通过此题。
