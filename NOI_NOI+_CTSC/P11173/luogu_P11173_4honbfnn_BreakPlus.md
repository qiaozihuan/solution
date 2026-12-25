考虑矩阵乘法的定义：在 $A \times B = C$ 中，$A_{i,j} \times B_{j,k}$ 将会贡献到 $C_{i,k}$。这和图上的路径相关。

在矩阵 $A$ 中，若 $A_{i,j}>0$，连一条 $i \to j$ 的有向边。

若令 $T = A^k$，则存在 $i,j$ 使得 $T_{i,j}>0$ 的充要条件是图中存在一个长度为 $k$ 的路径。

若图中存在环（包括自环）显然 $f(A)=0$。因此只需要考虑所有拓扑图。

对于一张基于 $A$ 建成的拓扑图 $G$，每次找到所有 $0$ 度点，并将它们及其连出去的边删去，不再考虑（即分层），直到图被删空。根据拓扑图分层的性质，层数（操作的次数）即为 $f(A)$。

----

经典的容斥 DAG 计数做法不能支持维护层数（至少容斥系数不会是简单的 $(-1)^{k-1}$）。

考虑一个很暴力的 DP，记 $f_{i,j}$ 表示目前图中有 $i+j$ 个点，共有 $j$ 个 $0$ 度点。

枚举 $k$，表示新图有 $k$ 个 $0$ 度点，$i+j+k$ 个点。那么原来的 $j$ 个 $0$ 度点必须至少向新的 $k$ 个点连一条边，而剩余的 $i$ 个点无所谓。

转移方程非常容易，略去。

```cpp
int n; ull a;
int dp[605][605], ans[605][605], C[605][605], pr[605][605], ps[605][605];
void init(){
	C[0][0]=1;
	for(int i=1;i<=600;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
}
void procedure(){
	scanf("%d%llu", &n, &a);
	a%=mod;
	dp[0][0] = 1;
	for(int i=0;i<=n;i++){
		for(int j=1;i+j<=n;j++){
			pr[i][j] = qpow((qpow(a, j)+mod-1)%mod, i)%mod;
			ps[i][j] = qpow(a, i*j);
		}
	}
	for(int i=0;i<n;i++)
		for(int j=0;i+j<n;j++){
			if(!dp[i][j]) continue;
			for(int k=1;i+j+k<=n;k++){
				ull coef=1ull*C[i+j+k][k]*pr[j][k]%mod*ps[i][k]%mod;
				dp[i+j][k]=(dp[i+j][k]+coef*dp[i][j])%mod;
				ans[i+j][k]=(ans[i+j][k]+1ull*coef*(ans[i][j]+dp[i][j]))%mod;
			}
		}
	int w=0;
	for(int i=1;i<=n;i++){
		w=(w+ans[n-i][i])%mod;
	}
	printf("%d\n", w);
}
```
