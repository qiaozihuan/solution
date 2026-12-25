### 题意：

给出一个矩阵，要求每行只能选一个节点，每列选的节点不能超过所有选的节点的一半，不能不选，给出每个节点的选择方案数，求总方案数。

### 思路：

定义：

$$s(i)=\sum_{j=1}^m a_{i,j}$$

首先易得总方案数为：

$$\Big(\prod_{i=1}^n (s(i)+1) \Big)-1$$

即每行选 $s(i)$ 里的一道菜或者不选，最后减去所有行都不选的方案数。

然后我们要减去减去有一列中选了大于 $\lfloor \frac{k}{2} \rfloor$ 道菜的方案数。

考虑动态规划算法，定义 $dp_{i,j,k,l}$ 表示对于前 $i$ 行，共选了 $k$ 道菜，且第 $j$ 道菜选了 $l$ 次，则状态转移方程为：

$$dp_{i,j,k,l} = dp_{i-1,j,k,l} + a_{i,j} \times dp_{i-1,j,k-1,l-1} + (s(i) - a_{i,j} )\times dp_{i-1,j,k-1,l}$$

其中上式的三项分别为第 $i$ 种烹饪方式什么也不选、选第 $j$ 种食材、选除了第 $j$ 种食材的其他食材，时间复杂度为 $O(N^3M)$。

最后贡献为：

$$\sum_{k=1}^n \sum_{i = \lfloor \frac{k}{2} \rfloor +1}^k dp_{n,j,k,i}$$

考虑进行优化，注意到，只要选第 $j$ 道菜的减去选其它所有菜的次数之和 $>0$ 那么就是有贡献的，那么考虑将 $k,l$ 压缩。

定义 $dp_{i,j,k}$ 表示对于前 $i$ 行，第 $j$ 种食材选的次数减去其他食材的次数和为 $k$ 的方案数，那么状态转移方程为：

$$dp_{i,j,k} = dp_{i-1,j,k} + a_{i,j} \times dp_{i-1,j,k-1} + (s(i)-a_{i,j}) \times dp_{i-1,j,k-1}$$

注意到 $k$ 的取值范围在 $[-n,n]$，整体偏移 $n$ 即可。

最后贡献为：

$$\sum_{i=1}^n dp_{n,j,i}$$

时间复杂度为 $O(N^2M)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=105,M=2020,mod=998244353; 
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,m,ans=1;
ll a[N][M],s[N];
ll dp[N][N<<1ll];
int main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			a[i][j]=read();
			s[i]=(s[i]+a[i][j])%mod;
		}
		ans=(ans*(s[i]+1))%mod;
	}
	ans--;
	for(int j=1;j<=m;j++){
		dp[1][n]=1,dp[1][n+1]=a[1][j],dp[1][n-1]=(s[1]-a[1][j]+mod)%mod;
		for(int i=2;i<=n;i++)
		  for(int k=-n;k<=n;k++)
			dp[i][k+n]=(dp[i-1][k+n]+a[i][j]*dp[i-1][k+n-1]%mod+(s[i]-a[i][j]+mod)%mod*dp[i-1][k+n+1]%mod)%mod;
		for(int i=1;i<=n;i++)
		  ans=(ans-dp[n][n+i]+mod)%mod;
		memset(dp,0,sizeof(dp));
	}
	write(ans);
	return 0;
}
```

这是一年前写的 code 了，码风可能有点不好看，见谅。
