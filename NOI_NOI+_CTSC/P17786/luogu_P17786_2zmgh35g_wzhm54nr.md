# 闲话

[灯](https://www.luogu.com.cn/article/8miymhrh)[侑](https://www.luogu.com.cn/article/2zmgh35g) 99！

这为啥是青啊，我的数数还是太弱了。~~出题人是不是故意给每对 CP 都放了一个简单题和一个难题让你磕不了。~~

# 思路

把 $|s_i|$ 拆到每一个节点上，设 $c_i=val_i+1$，那么答案就是 $\prod\limits_{i=1}^k\sum\limits_{x\in s_i}c_x$。

可以先学习一下 Product Trick，比如[这题](https://qoj.ac/problem/20248)。对于每一条重链，我们都给她一个标记，在这条链结束的时候必须有且仅有一个标记。这样，一条链的情况就是任选一个点打标记的贡献之和，即 $\sum c_x$；两条链的情况就是各自任选一个点打标记的贡献之和，即 $\sum_x\sum_y c_xc_y=(\sum c_x)\times(\sum c_y)$。以此类推，对于更多条链也会是成立的，于是你学会了 Product Trick。

设 $f_{i,j,k}$ 表示考虑到前缀 $i$，现在有 $j$ 条重链没有标记，$k$ 条重链已经标记过了。转移分讨当前节点是重儿子还是轻儿子。设 $w=a_{i+1}$。

- 轻儿子，单开一条重链：
  - 不打标记，$f_{i+1,j+1,k}\leftarrow f_{i,j,k}\times (j+k)$。
  - 打标记，任选是否结束该重链：$f_{i+1,j,k(+1)}\leftarrow f_{i,j,k}\times (j+k)\times w$。

- 重儿子，接着之前的重链：
  - 延续一条原本没打上标记的重链：$f_{i+1,j,k}\leftarrow f_{i,j,k}\times j$。
  - 给一条原本没打上标记的重链打上标记，任选是否结束该重链：$f_{i+1,j-1,k(+1)}\leftarrow f_{i,j,k}\times j\times w$。
  - 延续一条已经打上标记的重链，任选是否结束该重链：$f_{i+1,j,k(-1)}\leftarrow f_{i,j,k}\times k$。

滚动数组即可做到空间复杂度 $O(n^2)$，时间复杂度 $O(n^3)$。
