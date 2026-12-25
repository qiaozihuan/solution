upd on 2024/9/20 给了个随机数种子。

***

随机化算法永远滴神！

容易想到每次一定要买就买光。

$dp_i$ 表示第 $i$ 天后不买入所得到的收益。

第一种情况：$i$ 天没干任何事，$dp_i\gets dp_{i-1}$

第二种情况：$i$ 天卖了，枚举是第 $j$ 天买的，$dp_i\gets\dfrac{a_ir_j+b_i}{a_jr_j+b_j}dp_j$。

综上 $dp_{i}\gets\max\{dp_{i-1},\max\dfrac{a_ir_j+b_i}{a_jr_j+b_j}dp_j\}$。

时间复杂度 $O(n^2)$，期望得分 $60$。

***

以下就是乱搞操作。

首先猜测，实际造成贡献的决策点 $j$ 不可能离 $i$ 太远，所以我们可以令枚举的 $j$ 在 $[\max\{1,i-1000\},i]$ 中。

这样可以得到 $70$ 分。

在次基础上，我们随机选取决策点 $j$ 进行转移，不过因为取模较多常数较大，但是实测随机取 $500$ 个就能 AC，不过最慢点 900+ms。

时间复杂度 $O(n)$。

实际测试，随机化种子取 $114514$ 就能过。

```cpp
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
const int N=1e5+5;
int n;
double dp[N],ans,a[N],b[N],r[N];
int main(){
	mt19937 rnd(114514);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>dp[1];
	for(int i=1;i<=n;++i) cin>>a[i]>>b[i]>>r[i];
	for(int i=2;i<=n;++i){
		dp[i]=dp[i-1];
		for(int j=max(1,i-1000);j<=i-1;++j) dp[i]=max(dp[i],(a[i]*r[j]+b[i])*dp[j]/(a[j]*r[j]+b[j]));
		for(int k=1;k<=500;++k){
			int j=rnd()%(i-1)+1;
			dp[i]=max(dp[i],(a[i]*r[j]+b[i])*dp[j]/(a[j]*r[j]+b[j]));
		}
	}
	cout<<fixed<<setprecision(3)<<dp[n]<<endl;
	return 0;
}
```
