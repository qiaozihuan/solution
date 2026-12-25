出题人题解。

对不起。

---




> - 给出长度为 $n$ 的序列 $(a_1,\dots,a_n)$ 以及 $m$ 个区间 $([l_1,r_1],\dots,[l_m,r_m])$
> - $q$ 次询问 $L,R,k$，求：
>$$\max\limits_{i=L}^R\sum\limits_{j=l_i}^{r_i}[a_j=k]$$
> - $n,m,q\le 2\times 10^5$。

----
规定本问题中任意变量的线性根号阶大于任意变量的线性对数阶大于任意变量的线性阶。

考虑阈值分治，设阈值为 $B$，记 $\text{cnt}_k=\sum\limits_{i=1}^n[a_i=k]$，$\text{occ}(k,i)=\sum\limits_{j=l_i}^{r_i}[a_j=k]$。

----

**Case 1：$\text{cnt}_k\ge B$。**

此时至多只有 $\mathcal{O}\left(\dfrac{n}{B}\right)$ 种 $k$。暴力枚举这些 $k$，维护前缀出现次数 $s_i=\sum\limits_{j=1}^i[a_j=k]$，可以求出任意 $\text{occ}(k,i)=s_{r_i}-s_{l_i-1}$，然后把 $\text{occ}(k,i)$ 看成一个序列 $\mathcal{O}(m)$ 建立线段树维护区间最大值。

预处理时间复杂度为 $\mathcal{O}\left(\dfrac{n(n+m)}{B}\right)$，查询时间复杂度为 $\mathcal{O}(q\log m)$。

----

**Case 2：$\text{cnt}_k< B$。**

对于每个 $k$，枚举她的询问，考虑钦定她在 $[l_i,r_i]$ 最左边出现的位置 $p$，此时只会有 $\mathcal{O}(B)$ 种 $p$。枚举 $p$，记在 $p$ 之前一个 $k$ 的位置为 $\text{lst}_p$，则一个区间中最左边的 $k$ 的位置为 $p$ 的必要条件是，$\text{lst}_p<l_i\le p$。此时，我们希望这样的区间的 $r_i$ 最大，这样才能包含尽量多的 $k$。沿用 Case 1 部分关于 $s_i$ 的定义，$p$ 对答案的贡献即为 $s_{\max r_i}-s_{\text{lst}_p}$。

现在，问题变成 $\mathcal{O}(qB)$ 次求：

$$\max\limits_{l_i\in\left[\text{lst}_p+1,p\right],i\in[L,R]}r_i$$

这是一个 $\text{4 side}$ 矩形 $\max$ 问题，有点困难做到单次较好的复杂度，考虑继续转化。

我们发现不需要限制 $l_i\ge \text{lst}_p+1$，即只需要求：

$$\max\limits_{l_i\le p,i\in[L,R]}r_i$$

考虑若 $k$ 在 $[l_i,r_i]$ 中出现得最多（若多个 $i$ 满足出现次数最多，则选择 $r_i$ 最大的那个；若仍存在多个满足条件的区间，则选择 $i$ 最小的那个），记其最左边出现位置为 $\text{lp}$。则在枚举到 $\text{lp}$ 这个位置时，$l_i$ 一定满足 $\text{lst}_{\text{lp}}<l_i\le \text{lp}$，且 $r_i=\max\limits_{l_j\in \left[\text{lst}_{\text{lp}}+1, p\right],j\in[L,R]}r_j$。对于 $l_j\le\text{lst}_{\text{lp}}$ 的部分，$r_j$ 一定不可能超过 $\ge r_i$，不然 $\text{occ}(k,j)>\text{occ}(k,i)$，与 $k$ 在 $[l_i,r_i]$ 中出现得最多矛盾。因此此时 $\max\limits_{l_j\le p,j\in[L,R]}r_j=r_i$。，则 $s_{r_i}-s_{\text{lst}_{\text{lp}}}=\text{occ}(k,i)$，因为根据 $\text{lst}$ 的定义，$\left[\text{lst}_{\text{lp}}+1,\text{lp}-1\right]$ 内没有出现 $k$。所以，正确答案被统计到了。记正确答案即最大出现次数为 $\text{ans}$。

考虑不合法的贡献，则此时求出 $\max r_i$ 后，其对应的 $l_i$ 均 $\le \text{lst}_p$，此时计算得到的 $s_{\max r_i}-s_{\text{lst}_p}<\text{occ}(k,i)\le \text{ans}$，因此不会对答案产生影响。

那么现在变成 $\text{3 side}$ 矩形 $\max$ 了。考虑扫描 $l_i$ 这一维，记当前扫描到 $x$，维护一个数组 $b_i=\max\limits_{l_j\le x,j=i}r_j$。然后解决所有限制为 $l_i\le x$ 的询问。

则需要支持 $\mathcal{O}(m)$ 次单点 $b_i$ 对定值 $v$ 取 $\max$，$\mathcal{O}(qB)$ 次区间查询 $\max\limits_{i=L}^R b_i$。要平衡这个东西，考虑一些 $\mathcal{O}(\sqrt{m})$ 修改 $\mathcal{O}(1)$ 查询的东西。

$\mathcal{O}(1)$ 查询区间最大值，考虑 ST 表。但是对于普通的 ST 表，难以支持修改。考虑以 $S=\mathcal{O}(\sqrt{m})$ 为块长分块，此时块长与块数 $T$ 同阶。对于一个位置 $i$，维护 $\text{pre}_i$ 表示 $i$ 到所在块开头的 $b_i$ 最大值，$\text{suf}_i$ 表示 $i$ 到所在块结尾的 $b_i$ 最大值。再对块间维护 ST 表 $\text{st}_{i,j}$，表示块 $j$ 至块 $j+2^i-1$ 内的 $b$ 最大值。

对于一次修改，修改位置 $i$ 所在块 $I$ 内，$i$ 前的位置的 $\text{suf}$ 需要对 $v$ 取 $\max$；$i$ 后的位置的 $\text{pre}$ 需要对 $v$ 取 $\max$。此时需要修改的位置数量为 $\mathcal{O}(\sqrt{m})$。


对于 $\text{st}$，考虑 $i\in[0,\lfloor\log_2 T\rfloor]$ 时，有多少个 $\text{st}_{i,j}$ 需要修改。此时以 $i$ 为起点长度为 $2^j$ 的区间必须包含 $I$，得到 $I-2^i+1\le j\le I$，此时会有 $\mathcal{O}\left(2^i\right)$ 个位置。

则修改位置的总数：

$$\sum\limits_{i=0}^{\lfloor\log_2T\rfloor}\mathcal{O}\left(2^i\right)=\mathcal{O}\left(2^{\lfloor\log_2T\rfloor+1}\right)$$

因为 $2^{\lfloor\log_2T\rfloor}\le 2^{\log_2 T}=T$，所以 $\mathcal{O}\left(2^{\lfloor\log_2T\rfloor+1}\right)=\mathcal{O}\left(2^{\lfloor\log_2T\rfloor}\times 2\right)=\mathcal{O}(T)=\mathcal{O}(\sqrt{m})$。

那么修改时间复杂度仍是 $\mathcal{O}(\sqrt{m})$。

对于区间查询，若 $L,R$ 不同块，则拿 $\text{pre}_L,\text{suf}_R$ 以及用 ST 表求出两个位置之间的块的 $b_i$ 最大值三者去合并答案，时间复杂度 $\mathcal{O}(1)$。

若 $L,R$ 同块，难以合并信息。考虑再维护一个 ST 表 $\text{tt}_{i,j}$ 表示 $j$ 下标至 $j+2^i-1$ 下标的 $b$ 最大值。只不过，我们 $i$ 仅需要维护到 $\lfloor\log_2 S\rfloor$ 即可，因为只需要支持块内查询，不需要太长的区间。那么单点修改的时候，对 $\text{tt}_{i,j}$ 需要修改的位置暴力修改，可以类似上面分析出来需要修改的位置为 $\mathcal{O}(\sqrt{m})$ 个。

那么我们就 $\mathcal{O}(\sqrt{m})$ 解决了 $\mathcal{O}(m)$ 次修改，$\mathcal{O}(1)$ 解决了 $\mathcal{O}(qB)$ 次小查询。但是还没完，仍然需要求出每个位置的 $[p,\max r_i]$ 之间有多少个 $k$。注意到当 $p$ 递增时，$\max r_i$ 不降，因为约束条件变宽松了。类似双指针即可维护出区间 $k$ 的出现次数。

具体而言，对于每种 $k$ 开一个 `vector` 按顺序存储其出现位置，记 $\text{id}_i$ 表示她是序列中从左至右第几个 $a_i$。那么 $p$ 右移对应 $\text{id}_p$ 变为上一个位置加 $1$。用一个单调递增的指针 $\text{pt}$ 维护最右的不超过 $\max r_i$ 的 $k$ 是从左至右的第几个，然后 $k$ 的出现次数即为 $\text{pt}-\text{id}_p+1$。代码中 $\text{pt}$ 维护的是最左边超过 $\max r_i$ 的位置，因此不用 $+1$。由于 $k$ 出现次数不超过 $B$，因此指针移动次数为 $\mathcal{O}(B)$。

如果把所有询问的答案求出来再跑双指针，则需要 $\mathcal{O}(qB)$ 的空间，无法接受。

注意到虽然有 $\mathcal{O}(qB)$ 个询问，但是她们所用到的 $p\in[1,n]$。且对于同一个 $p$，她只会被 $k=a_p$ 的询问使用。因此不需要存储下 $\mathcal{O}(qB)$ 个询问，而是对每个询问维护一个指针 $\text{pt}_i$，并在扫描线扫到 $x$ 后，遍历 $k=x$ 的所有输入的询问并进行查询，然后用该询问对应的 $\text{pt}_i$ 跑双指针并更新前缀最大值。

这样一来仅需要对于每种 $k$ 存下询问，一共 $\mathcal{O}(q)$ 个。并且每个询问只会被 $\mathcal{O}(B)$ 个位置遍历，一次遍历花费 $\mathcal{O}(1)$ 时间查询、更新前缀最大值以及双指针。而 $\mathcal{O}(B)$ 次遍历的双指针中指针移动次数总和为 $\mathcal{O}(B)$，因此查询总时间复杂度还是 $\mathcal{O}(qB)$。

----

平衡一下两部分，取 $B=\mathcal{O}\left(\sqrt\dfrac{n(n+m)}{q}\right)$ 时，时间复杂度为 $\mathcal{O}\left(\sqrt{n(n+m)q}+m\sqrt m\right)$。

当然，Case 1 部分的 $s$ 也可以直接用一个 $\mathcal{O}(\sqrt n)$ 区间加 $\mathcal{O}(1)$ 单点查的分块维护。这样对于每种出现次数 $\ge B$ 的权值，总的修改次数是 $\mathcal{O}(n)$ 的，因此分块预处理的时间复杂度与阈值无关，为 $\mathcal{O}(n\sqrt n)$。当 $m$ 较小时，可以对 $\mathcal{O}(m)$ 个区间的左右端点离散化，这样修改时间复杂度变为 $\mathcal{O}(n\sqrt m)$。

那么需要平衡的部分为 $\mathcal{O}\left(\dfrac{mn}{B}\right)$ 和 $\mathcal{O}(qB)$。取 $B=\mathcal{O}\left(\sqrt{\dfrac{nm}{q}}\right)$ 时，时间复杂度为 $\mathcal{O}\left(n\sqrt {\min\{n,m\}}+m\sqrt m+\sqrt{nmq}\right)$。

事实上，在前缀和做掉 $\text{cnt}_k\ge B$ 的询问后，先对于 $L,R$ 位于同一个块的询问，用上面这个分块做掉，再使用扫描线 + 分块 + ST 表处理剩余的询问，就不需要 $\text{tt}$ 这个 ST 表了。这样会比不提前做 $L,R$ 同块的询问快一点。

本题中可以认为 $n,m,q$ 同阶，std 取 $B=\mathcal{O}(\sqrt n)$，时间复杂度为 $\mathcal{O}(n\sqrt n)$。但是在三者不同阶的情况下这个时间复杂度并不是最优的。而且不能把 $S$ 取成 $\mathcal{O}(\sqrt n)$ 而是应该取成 $\mathcal{O}(\sqrt m)$。因为此时是对区间序列分块，要平衡 $\mathcal{O}(S)$ 和 $\mathcal{O}\left(\dfrac{m}{S}\right)$。

空间复杂度为 $\mathcal{O}(m\log m)$，瓶颈在于 ST 表。

因为要卡掉 $\mathcal{O}(qB\log m)$ 的做法所以本题有点卡常，但是过了一车？？？结果把一些不是阈值分治的单根号做法卡了。同时也要卡掉 $\mathcal{O}(qB)$ 空间的做法。但是出题人忘记给这一档分配一点部分分了，不知道有没有人写这个。对不起。对不起。对不起。我紫菜。



----

闲话部分。

其实本来题目叫做 Railgun 且背景有一张御坂美琴的图。但是后来为了纪念一些发生的重要的事情，题目名称和背景变成了现在这个样子。

致敬传奇出题人 @[critnos](https://www.luogu.com.cn/user/203623) 和传奇题目 [P8571 [JRKSJ R6] Dedicatus545](https://www.luogu.com.cn/problem/P8571)。不难发现本题是 P8571 的严格加强版以及题目描述中出现的动漫人物有着紧密联系。

![](https://cdn.luogu.com.cn/upload/image_hosting/2cadaup2.png?x-oss-process=image/resize,m_lfit,h_1700,w_2025)
![](https://cdn.luogu.com.cn/upload/image_hosting/4r5h2ma6.png?x-oss-process=image/resize,m_lfit,h_1700,w_2205)
![](https://cdn.luogu.com.cn/upload/image_hosting/3288hdo9.png?x-oss-process=image/resize,m_lfit,h_1700,w_2025)

事实上，P8571 可以使用后缀数组转化到本题上来。你可能会问 P8571 还要一个后缀数组那不是比本题更难吗？其实不然，考虑 P8571 中 $n$ 个字符串的排名区间 **均能够对应一棵后缀树上的子树**。而子树显然是弱于序列上的区间的。举个例子：区间众数目前只能做到 $\mathcal{O}(n\sqrt n)$（暂时不考虑 [P5048 [Ynoi2019 模拟赛] Yuno loves sqrt technology Ⅲ](https://www.luogu.com.cn/problem/P5048) 中提到的 $\mathcal{O}\left(n^{1.48541}\right)$ 做法），而子树众数可以通过 dsu on tree 做到 $\mathcal{O}(n\log n)$。

不过其实我也不知道 P8571 中出题人给的猫树分治 + ACAM + 虚树 + 分块做法每部分放到本题中来是否能找到平替的东西。
