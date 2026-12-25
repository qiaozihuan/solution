首先有一个观察：如果一个 $a$ 可以生成，则取 $p=a$ 一定可以生成它。

证明，考虑由于加入元素不会减小前缀最大值，因此依次从前往后加入元素一定能使所有元素都最可能成功加入。

于是我们就观察到了一个性质：对于一个可以生成的 $a$，每一个 $a_i$ 都满足 $i\ge x_{a_i}$ 或者 $y_{a_i}\le\max_{1\le k<i}a_k$。

这个性质是很基本的，都应该能观察到。

看到数据范围 $n\le5000$，再考虑加入元素只和当前位置和前缀最大值有关，可以口胡一个 $dp_{i,j}$ 表示填了前 $i$ 个位置，最大值为 $j$。

转移，当时做题这里卡了。我们考虑枚举下一位填什么，枚举 $1\le k\le n$，首先一个 $k$ 要能转移，一定要满足 $x_k\le i+1\lor y_k\le j$。然后分类讨论 $k\le j$ 和 $k>j$ 的情况。

$k>j$，则最大值会改变，$dp_{i,j}\to dp_{i+1,k}$。

$k\le j$，则最大值不会改变，$dp_{i,j}\to dp_{i+1,j}$。什么你问会不会计重？

会的兄弟会的，所以我们使用简单容斥。发现计重的都是之前放下来过的元素这里再放一次。注意到之前放下来过的元素现在一定都能再放下来（因为下标和前缀最大值都不减）所以最后直接 $-i\times dp_{i,j}\to dp_{i+1,j}$ 即可。

于是我们就有了一个 $n^3$ 的 $dp$。写出简化代码：

```cpp
for(int i=1;i<n;++i)for(int j=1;j<=n;++j){
	int cnt=0;
	for(int k=1;k<=n;++k)if(x[k]<=i+1||y[k]<=j){
		if(k<=j)++cnt;
		else dp[i+1][k]=dp[i+1][k]+dp[i][j];
	}
	dp[i+1][j]=dp[i+1][j]+dp[i][j]*(cnt-i);
}
```

考虑优化。对于 $k\le j$ 的情况，$cnt$ 显然可以使用二维前缀和进行预处理。考虑条件 $(x_k\le i+1\lor y_k\le j)\land k\le j$，对满足其条件的 $(i,j)$ 集体 $+1$，容斥一下就是对 $x_k\le i+1\land k\le j$ 和 $y_k\le j\land k\le j$ 集体 $+1$，对 $x_k\le i+1\land y_k\le j\land y_k\le j$ 集体 $-1$。

对于 $k>j$，注意到同一层 $dp$ 内 $i+1$ 不变，因此 $x_k\le i+1$ 可以基本不管，记前缀和 $f_q$ 表示 $\sum_{p=1}^{q}dp_{i,p}$，则对 $x_q\le i+1$ 有转移 $f_{q-1}\to dp_{i+1,q}$。

然后小容斥一下，考虑 $x_k>i+1\land y_k\le j\land k>j$ 的情况，即 $x_k>i+1\land y_k\le j<k$，此时转移是一个区间，对于 $x_q>i+1\land y_q<q$ 进行转移 $f_{q-1}-f_{y_q-1}\to dp_{i,q}$。

于是就开心的做完了。场上最后半个小时极限做完~~还把后面两题的分能骗的全骗到了喜提全场钩子数严格前缀最小值。~~

建议做这种雷霆优化题一定要先把暴力写出来再慢慢优化。贴出简化代码：

```cpp
void add(int x1,int x2,int y1,int y2,int z){
	sum[x1][y1]+=z;
	sum[x2+1][y1]-=z;
	sum[x1][y2+1]-=z;
	sum[x2+1][y2+1]+=z;
}
void solve(){
	for(int i=1;i<=n;++i)if(x[i]==1)dp[1][i]=1;
	for(int i=1;i<=n;++i){
		add(x[i],n,i,n,1);
		add(1,n,max(y[i],i),n,1);
		add(x[i],n,max(y[i],i),n,-1);
	}
	for(int i=1;i<=n;++i)for(int j=1;j<=n;++j)sum[i][j]+=sum[i-1][j]+sum[i][j-1]-sum[i-1][j-1];
	for(int i=1;i<n;++i){
		for(int j=1;j<=n;++j)f[j]=f[j-1]+dp[i][j];
		for(int j=1;j<=n;++j)dp[i+1][j]+=dp[i][j]*(sum[i+1][j]-i);
		for(int j=1;j<=n;++j)if(x[j]<=i+1)dp[i+1][j]+=f[j-1];
		else if(y[j]<j)dp[i+1][j]+=f[j-1]-f[y[j]-1];
	}
	cout<<dp[n][n]<<"\n";
}
```
