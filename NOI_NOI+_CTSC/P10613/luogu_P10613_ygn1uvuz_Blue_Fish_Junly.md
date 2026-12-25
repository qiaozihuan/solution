典题。问题即给定 $n$，求出 $n$ 的分拆数 $p(n)$。

考虑根号分治，设阈值为 $v$。

#### 算法 A

定义 $dp_i$ 表示仅用 $1 \sim v-1$ 内的数，拼出 $i$ 的方案数，其中 $i \le n$。

显然有多重背包转移，时间复杂度 $\mathcal{O}(nv)$。

#### 算法 B

定义 $f_{i,j}$ 表示仅用 $j$ 个 $\ge v$ 的数拼出 $i$ 的方案数，其中 $i \le n$。

转移分两类：

- 所有数都 $>v$，此时继承 $f_{i-j,j}$ 即可；
- 存在数 $=v$，此时继承 $f_{i-v,j-1}$ 即可。

时间复杂度 $\mathcal{O}(\dfrac{n^2}{v})$。

### 整合

合并两个算法的结果看似需要卷积，但因为只用获取一项，点积的时间复杂度 $\mathcal{O}(n)$。

取 $v=\sqrt{n}$ 则达到该做法时间复杂度的谷值 $\mathcal{O}(n \sqrt{n})$。

```cpp line-numbers
#include<bits/stdc++.h>
#define N 200002
#define B 452
using namespace std;
const int P=(int)1e9-401, p=P-1;
int n,m,v,dp[N],g[N],f[N][B],ans,res=1;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin>>n>>m;
	v=sqrt(n)+1;
	dp[0]=g[0]=1;
	for(int i=1; i<=v-1; i++)
		for(int j=i; j<=n; j++) dp[j]=(dp[j]+dp[j-i])%p;
	f[0][0]=1;
	for(int j=1; j<=n/v+1; j++)
		for(int i=j*v; i<=n; i++)
			f[i][j]=(f[i-v][j-1]+f[i-j][j])%p, g[i]=(g[i]+f[i][j])%p;
	for(int i=0; i<=n; i++) ans=(ans+1ll*dp[i]*g[n-i]%p)%p;
    while(ans) {
        if(ans&1) res=(1ll*res*m)%P;
        m=(1ll*m*m)%P; ans>>=1;
    }
    cout<<res;
	return 0;
}
```
