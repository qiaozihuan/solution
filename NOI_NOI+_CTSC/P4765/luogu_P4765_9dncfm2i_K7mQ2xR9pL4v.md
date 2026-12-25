考虑一套已经选定了的方案，其总价值为 $\sum c_i$，因为 $c_i \geq 0$，所以我但凡买个某个东西一定是会有收益的，那么小恶魔也一定会去尝试使用魔法，所以于一个长度为 $len$ 的方案，小恶魔拿走其中 $len-1$ 个物品后，剩下的一个一定得是 $v_i$ 最大的才能止损，前面的顺序其实无关紧要，但是为了 dp 时枚举 $v_i$ 最大时需要从大到小排序。

定义 dp 状态 $dp_{i,j}$ 为选到第 $i$ 个物品，最多使用 $j$ 次魔法后的最大价值。

不使用魔法显然只能拿 $i$ 这个物品，所以 $dp_{i,0}=v_i-c_i$。  
使用 $j$ 次魔法时还需要考虑如果我以 $dp_{i,0}$ 作为开头是否会比他更好一些和与前面方案比较，则 $dp_{i,j}=\max(dp_{i-1,j-1},\min(dp_{i,0},dp_{i,j-1}-c_i))$，此处 $dp_{i,0}$ 等价于 $v_i-c_i$。

复杂度 $O(tnk)$。

```cpp
const int N=2e5+19;
int dp[N][15];
struct node {
	int v, c;
	bool operator<(const node&a)const{
		return v>a.v;
	} 
} a[N];
void solve() {
	int n=read(),k=read();
	for (int i=1;i<=n;++i) read(a[i].v,a[i].c);
	sort(a+1,a+1+n);
	for (int i=1;i<=n;++i) dp[i][0]=max(a[i].v-a[i].c,dp[i-1][0]);
	for (int i=1;i<=n;++i) for (int j=1;j<=k;++j) dp[i][j]=max(dp[i-1][j],min(a[i].v-a[i].c,dp[i-1][j-1]-a[i].c));
	write(dp[n][k],'\n');
}
```
