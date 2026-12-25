数学题。

其实在上一个题中就看出来可能每个联通块都是连续的。

也就是说不存在 $x<y<z$，满足 $x,z$ 在一个联通块，$y$ 不在这个联通块。

由于 $x,z$ 在一个联通块，存在 $u\le x$，$v\ge z$，满足 $p_u>p_v$。

假设存在 $y$，那么 $p_y<p_v$，$p_y>p_u$，显然不可能，所以每个联通块连续。

同样的证明方法，任意导出子图的联通块情况同理。

于是考虑 DP。

我们考虑 $S$ 为空的情况。

考虑 $i$ 增大过程中，$p_i$ 每次大小选择原来 $p$ 排列中的一个位置插入，插入分别对应边权乘积为 $1$，$a_i$，${a_i}^2$，一直到 ${a_i}^{i-1}$。

显然和之前无关，所以就是 $\prod_{i=1}^n \sum_{j=0}^{i-1}{a_i}^j$。

当 $S$ 只有一个元素时，问题转化成需要让 $1\sim x$ 导出子图联通有多少方案。

先考虑 $x=n$。

考虑 $dp_i$ 表示只考虑 $1\sim i$ 号点，它们联通的方案数。

我们去掉 $i$ 号点以后形成若干连续的联通块，其中第一个联通块是 $1\sim j$ 的，为了不联通，每一个联通块中的所有数都比之前联通块的所有数大，因此第一个联通块 $p$ 的最大值是 $j$。

考虑此时 $p_i$ 需要把以前的块都吃掉，所以要保证 $p_i<p_j$ 即可。

然后插入方法就有 $j$ 种，权值是 $\sum_{c=i-1-j+1}^{i-1} {a_i}^c$。

考虑如果确定 $j$，我们不关系 $j\sim i-1$ 的情况，只需要不联通即可，考虑从 $j+1$ 开始，$k$ 插入时有 $k-j$ 种方案，也就是 $\prod_{k=j+1}^{i-1}\sum_{t=0}^{k-j-1} {a_k}^t$。

$dp_i=\sum_{j=1}^{i-1}dp_j\times(\sum_{c=i-1-j+1}^{i-1} {a_i}^c)\times(\prod_{k=j+1}^{i-1}\sum_{t=0}^{k-j-1} {a_k}^t)$。

我们考虑 $x\not= n$，后面相当于随便处理，对着转移的时候 $j+1$ 到 $i-1$ 的办法处理即可。

如果扩展到全部呢？

考虑如果满足 $S$ 集合中的 $d$ 个元素，那么这个方案贡献 $2^d$。

考虑设 $dp_i$ 表示只考虑 $1\sim i$，$1\sim i$ 是一个联通块的所有方案**贡献和**。

考虑如果 $dp_i$ 算出来了，那么计算答案的时候需要枚举 $i$，然后计算不存在 $j>i$ 和 $1\sim i$ 是一个联通块的方案数，乘上 $dp_i$ 即可，最后合起来。

考虑 $dp_i$ 其实和上面转移差不多，但是每次找到一个 $i$ 的时候如果 $i\in S$，那么将 $dp_i$ 乘上 $2$ 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
int ksm(int a,int b){//我也不知道为啥我要写快速幂，反正看到取模就顺手写了
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
int z[5009][5009];
int a[5009];
int cc[5009][5009];
int dp[5009];
bool b[5009];
inline void _main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		z[i][0]=1;
		for(int j=1;j<=i;j++){
			z[i][j]=z[i][j-1]*a[i]%mod;
		}
		for(int j=1;j<=i;j++){
			z[i][j]+=z[i][j-1];
			z[i][j]%=mod;
		}
	}
	for(int i=1;i<=n;i++){
		cc[i][i-1]=1;
		cc[i+1][i]=1;
		for(int j=i;j<=n;j++){
			cc[i][j]=cc[i][j-1]*z[j][j-i];
			cc[i][j]%=mod;
		}
	}
	cc[n+1][n]=1;
	
	for(int i=1;i<=n;i++){
		char t;
		cin>>t;
		if(t=='1'){
			b[i]=1;
		}else{
			b[i]=0;
		}
	}
	dp[1]=1;
	if(b[1]){
		dp[1]*=2;
	}
	for(int i=2;i<=n;i++){
		dp[i]=0;
		for(int j=1;j<i;j++){
			dp[i]+=dp[j]*cc[j+1][i-1]%mod*(z[i][i-1]-z[i][i-j-1]+mod)%mod;
			dp[i]%=mod;
		}
		if(b[i]){
			dp[i]*=2;
			dp[i]%=mod;
		}
	}
	int ans;
	ans=0;
	for(int i=1;i<=n;i++){
		ans+=dp[i]*cc[i+1][n]%mod;
		ans%=mod;
	}
	cout<<ans<<"\n";
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
