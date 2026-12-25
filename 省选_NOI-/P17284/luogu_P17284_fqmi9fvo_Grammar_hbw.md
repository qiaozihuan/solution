:::info[提示 1]
先考虑什么样的序列是愚蠢的。
:::

:::info[提示 2]
考虑 dp 计数。
:::

:::info[提示 3]
把计数 dp 优化到平方。再考虑 $x$。
:::

结论：一个序列是愚蠢的的充要条件为：

- 和为 $n$。
- 如果两个 $1$ 相邻，则它们的下标要等于前缀和。
- 大于 $1$ 的数不相邻。

证明：

先证充分性。显然过程中和不变，所以和恒为 $n$。考虑操作过程，如果你操作了某个位置，它旁边的位置会变成 $0$，也就是不能有两个操作过的位置相邻。显然大于 $1$ 的位置一定操作过。考虑等于 $1$ 的位置。如果它没操作过，那它左边的和是保持不变的（只有操作它才能改变这个和）。

再证必要性。考虑所有非 $0$ 的数，由于它们的和为 $n$，可以将原序列划分为若干段使得每段的长度依次为这个数。显然你可以通过操作一个数旁边的 $0$ 来移走这个数，然而这个 $0$ 旁边必须也是 $0$。将每段从第二个数依次操作到倒数第二个数、然后移动即可。

设 $f_{i,j,0/1/2}$ 为前 $i$ 个数和为 $j$ 且第 $i$ 个数是 $0/1/>1$ 的方案数。

有

$$f_{i,j,0}=\sum_{n=0}^2 f_{i-1,j,n}$$
$$f_{i,j,1}=x_i(f_{i-1,j-1,0}+[i=j]f_{i-1,j-1,1})$$
$$f_{i,j,2}=\sum_{n=2}^j x_i^n f_{i-1,j-n,0} $$
。我们定义 $$s_{i,j}=\sum_{n=0}^j f_{i,j,0} x_{i+1}^{-j}$$，则 $f_{i,j,2}$ 的转移可以写成

$$ f_{i,j,2}=x_i^j s_{i-1,j}$$。直接转移即可 $O(n^2)$，答案为 $\sum_{i=0}^2 f_{n,n,i}$。注意不要每次转移都去求快速幂，可以先提前处理逆元，转移过程中增加幂次（代码中的 hbw 和 qwq 变量）。使用滚动数组优化空间避免 MLE。

:::info[Code Time]
```
#include <bits/stdc++.h>
using namespace std;
const int mod=1000000007,N=8007;
typedef long long li;
li f[2][N][3],s[2][N],x[N],inv[N]; // 不开 long long 容易因为最后输出答案没加 0ll 而见祖宗。
int qpow(int a,int b){
	int ans=1;
	for(;b;b>>=1,a=1ll*a*a%mod) if(b&1) ans=1ll*ans*a%mod;
	return ans;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	int n;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>x[i],inv[i]=qpow(x[i],mod-2);
	f[0][0][0]=1;
	for(int i=0;i<=n;i++) s[0][i]=1;
	for(int i=1;i<=n;i++){
		int qwq=1;
		for(int j=0;j<=n;j++){
			f[i&1][j][0]=(f[(i^1)&1][j][0]+f[(i^1)&1][j][1]+f[(i^1)&1][j][2])%mod;
			if(j>=1) f[i&1][j][1]=1ll*x[i]*(f[(i^1)&1][j-1][0]+(i==j)*f[(i^1)&1][j-1][1])%mod;
			if(j>=2) f[i&1][j][2]=1ll*qwq*s[(i^1)&1][j-2]%mod;
			qwq=1ll*qwq*x[i]%mod;
		}
		s[i&1][0]=f[i&1][0][0];
		for(int j=1,hbw=inv[i+1];j<=n;j++) s[i&1][j]=(s[i&1][j-1]+1ll*hbw*f[i&1][j][0])%mod,hbw=1ll*hbw*inv[i+1]%mod;
	}
	cout<<(f[n&1][n][0]+f[n&1][n][1]+f[n&1][n][2])%mod<<'\n';
	return 0;
}
```
:::
