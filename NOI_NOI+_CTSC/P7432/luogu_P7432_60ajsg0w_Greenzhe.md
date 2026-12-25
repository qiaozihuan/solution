### 简要题意

现有 $n$ 种物品，对于第 $i$ 种物品最多买 $t_i$ 件，同时其价格为 $c_i$ 元/件、价值为 $v_i$ 每件。

设 $f(i)$ 表示带了 $i$ 元钱购买这 $n$ 种物品，能获得的最大价值。

回答 $Q$ 次询问，每次询问给出区间 $[l,r]$，求：假如区间 $[l,r]$ 内的物品不能买，$\sum_{i=1}^m f(i)$ 的值。

$n,m,Q \le 10^3$，$t_i,c_i \le 10^3$，$v_i \le 2.5 \times 10^5$，强制在线。

### 思路分析

很明显本题的物品是一个**多重背包模型**。

考虑此题不带修改的版本：按照多重背包的一般思路，设 $F_{i,j}$ 表示前 $i$ 个物品，带了 $j$ 元钱能获得的最大价值。注意到：**强制不买 $l \sim r$ 号物品，就相当于对前缀区间 $[1,l)$ 和后缀区间 $(r,n]$ 的物品做背包**。因此就得到了本题的暴力做法：对于每个询问直接暴力 DP，时间复杂度最好能做到 $\mathcal O(qnm)$。

考虑优化。如果对每个前缀和每个后缀暴力预处理，询问时再 $\mathcal O(m^2)$ 合并前、后缀，最好可以做到 $\mathcal O(nm+qm^2)$。这个算法另一篇题解已经讲得很详细了，这里不再赘述。

如何部分预处理？考虑**分块**。重新定义 $F_{i,j,k}$ 表示块编号在区间 $[1,i]$ 或 $[j,\text{tot}]$ 内，带了 $k$ 元钱能获得的最大价值。预处理 $F$ 时，类似于双指针，值从相邻的块添加当前块内的物品而来。具体操作见代码。这部分的时间复杂度最好能做到 $\mathcal O(nm \sqrt{n})$，视多重背包的优化程度而定。

询问时只要先把整块的答案拿过来，再合并散块上的物品即可。处理单次询问，时间复杂度 $\mathcal O(m\sqrt{n})$。

### 代码实现

以下代码片段实现的算法，时间复杂度 $\mathcal O((n+q)m \sqrt{n} \log n)$，带 log 的原因是使用了二进制优化。

```cpp
inline void add(ll dp[],int x){ // 将第 x 种物品添加到 dp 数组
	for(auto t:G[x]) // G[x]: 第 x 种物品，已经过二进制优化预处理的物品集合
		for(int k=m;k>=t.w;--k)
			max_eq(dp[k],dp[k-t.w]+t.v);
}

pair<ll,ll> query(int l,int r){
	int b1=bl(l), b2=bl(r); // bl(x)：x 所处的块
	cpy(dp,f[b1-1][b2+1]); // 整块复制预处理的答案
	for(int i=L(b1);i<l;++i) add(dp,i);
	for(int i=R(b2);i>r;--i) add(dp,i); // 散块直接添加
	ll sum=0, xsum=0;
	for(int i=1;i<=m;++i){
		sum=(sum+dp[i])%MOD;
		xsum^=dp[i];
	}
	return make_pair(sum,xsum);
}
```

以下是预处理部分的代码（片段）：

```cpp
for(int i=1;i<=n;++i){
	int c=cnt[i]; // cnt：物品个数
	for(int b=1;b<=c;b*=2) // 二进制优化
		G[i].emplace_back(b*w[i],b*v[i]), c-=b;
	if(c>0) G[i].emplace_back(c*w[i],c*v[i]); // w：代价，v：价值
}
for(int i=0;i<=num;++i){ // 预处理 F
	if(i>0){
		for(int j=L(i);j<=R(i);++j) add(dp,j);
		cpy(f[i][num+1],dp);
	}
	for(int j=num;j>i;--j){
		cpy(f[i][j],f[i][j+1]);
		for(int k=L(j);k<=R(j);++k) add(f[i][j],k);
	}
}
```

叠甲：本人水平有限，有锅请随时找我修。
