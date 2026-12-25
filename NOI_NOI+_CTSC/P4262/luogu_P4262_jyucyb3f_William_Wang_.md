本文摘自于我的博客 [轮廓线 dp 插头 dp](https://blog.csdn.net/weixin_73113801/article/details/132161007)。

# IV. 铺砖类问题

## [UVA Tiling Dominoes](https://www.luogu.com.cn/problem/UVA11270)

令 $m$ 为行列较小数，易得 $m \le 10$。本题测试组数未知，用了多测记忆化的 trick。

SOL1：按行转移，记 $f(i,S)$ 表示填完了前 $i$ 行，第 $i+1$ 行状态为 $S$ 的方案数。每次转移 $2^m$ 生成下一行的状态，时间复杂度 $O(n4^m)$。[代码](https://www.luogu.com.cn/paste/6wkqpfjs)

SOL2：按格转移，记 $f(i,j,k)$ 表示当前决策格为 $(i,j)$，且当前决策格 **未被考虑**，轮廓线状态为 $k$ 的方案数。转移的时候注意特判第一行的情况。[代码](https://www.luogu.com.cn/paste/b14n9hvx)。

## [[Code+#3] 白金元首与莫斯科](https://www.luogu.com.cn/problem/P4262)

考虑枚举障碍物做轮廓线 dp，时间复杂度 $O(n^2m^22^m)$。[代码](https://www.luogu.com.cn/paste/3blfubar)

考虑正反处理出到 $(i,j)$ 的合法方案数 $f,g$。$(i,j)$ 变成障碍物时在不同状态下将 $(i,j)$ 的 $f,g$ 合并。若采用轮廓线 dp，合并时需要 $O(m)$ 考虑在同一列上均为 $0$ 时填或不填。时间复杂度 $O(nm^24^m)$，甚至劣于第一种算法。

考虑记录插头，这样在合并 $f,g$ 时，$f$ 的状态可以确定唯一的 $g$ 状态，合并复杂度降为 $O(1)$。时间复杂度 $O(nm2^{m+1})$。[无取模代码](https://www.luogu.com.cn/paste/g4fc3ihp)。[AC 代码](https://www.luogu.com.cn/paste/lmyt062y)。
