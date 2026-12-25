注意到，对于 $A,B$ 不相同的部分的操作次数，等于将这些部分直接展开。

考虑两种情况。

- 对于 $A = C(E)G,B = D(F)H$，其中 $C,D$ 是长度相等的括号序列，$E,F$ 是长度相等的括号序列。计使得括号序列 $A$ 等于 $B$ 的操作次数为 $\operatorname{f}(A,B)$，那么 $\operatorname{f}(A,B)=\operatorname{f}(C,D)+\operatorname{f}(E,F)+\operatorname{f}(G,H)$。

- 计使得括号序列 $A$ 完全展开的（平铺括号序列）的操作次数为 $\operatorname{g}(A)$，$\operatorname{f}(A,B) = \operatorname{g}(A) + \operatorname{g}(B)$。

  这里展开说说如何处理 $\operatorname{g}(A)$，计 $\operatorname{h}(A)$ 为将 $A$ 完全嵌套的操作数。

  对于 $A=B(C)D$，$\operatorname{g}(A) = \operatorname{g}(B) + (\operatorname{h}(C) + 1) + \operatorname{g}(D) + 1$，$\operatorname{f}(A) = \operatorname{g}(B) + (\operatorname{h}(C) + 1) + \operatorname{g}(D)$。

  对于 $A = BCD$，$\operatorname{g}(A) = \operatorname{g}(B) + \operatorname{g}(C) + \operatorname{g}(D) + 2$，$\operatorname{f}(A) = \operatorname{g}(B) + \operatorname{g}(C) + \operatorname{g}(D) + 1$。

那么这题就做完了。

注意不能简单地写判断某一个位置上的括号在 $A,B$ 中跟它配对的括号的位置相等，来判断能不能按照上述第一种情况处理，而需要单独处理的个问题。

复杂度 $O(n)$。
