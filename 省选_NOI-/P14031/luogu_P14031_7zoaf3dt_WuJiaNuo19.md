[LINK](https://www.luogu.com.cn/problem/P14031) 

讲一下我的收获。

对于 $\sum_{i=1}^{n} \prod a_i^{t_i}$

$\prod_{i=1}^{n} \sum a_i^{t_i}$

这两个东西其实是相等的，就是类似母函数，每一个被选一次再乘起来。

然后就是思路：记 $t_i$ 为 $i$ 对应的逆序对数量
那么原本的答案可以转换为二式。

对于一个联通块，它一定是连续的（通过反证法易得）
且前面联通块中的每一个值一定比后面中的小（不然又联通了）。

固定一个排列 $p$，它的边权是确定的，那么如果有 $k$ 个满足 $[1, x]$ 联通的 $x$，那么它的边权贡献 $2^k$。

然后考虑 dp，记 $f_i$ 表示长度为 $i$ 的排列，满足 $1-i$ 联通

计算它的权值总和，如果其中有 $k$ 个属于 $S$ 的联通前缀，则乘以 $2^k$。

考虑枚举第一个联通块 $[1, i]$，那么有 $f_i+=f_j \times mul_{i+1,j-1}$（$[i+1, j-1]$ 里面的随意）。

第 $i$ 个为了与第一个联通（后面的都比第一个联通块里面的大，与第一个联通了就与其他的联通了），所以前面最多 $j-1$ 个比它小的，所以前面有 $[i-1,i-j-1]$ 比它大的。所以再乘上 $pw_{i,i-1}-pw_{i,i-j-1}$ 即可。

最后如果 $i$ 在 $S$ 中，$f_i$ 要乘 $2$。

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 5e3+5,mod = 998244353;
int n,T,a[N];string s;
bool ok[N];
int mul[N][N],pw[N][N],f[N];
void solve(){
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i];
	cin>>s;
	for(int i=1;i<=n;++i)ok[i]=(s[i-1]=='1');
	for(int i=1;i<=n;++i){
		pw[i][0]=1;int m=1;
		for(int j=1;j<i;++j){
			m=m*a[i]%mod;pw[i][j]=(pw[i][j-1]+m)%mod;
		}
	}
	for(int i=1;i<=n;++i){
		mul[i][i-1]=1;mul[i+1][i]=1;
		for(int j=i;j<=n;++j){
			mul[i][j]=mul[i][j-1]*pw[j][j-i]%mod;
		}
	}
	f[1]=(ok[1]?2:1);
	for(int i=2;i<=n;++i){
		f[i] = 0;
		for(int j=1;j<i;++j){
			f[i]=(f[i]+f[j]*mul[j+1][i-1]%mod*(pw[i][i-1]-pw[i][i-j-1]+mod))%mod;
		}
		if(ok[i]) f[i]=f[i]*2%mod;
	}
	int ans = 0;
	for(int i=1;i<=n;++i)ans=(ans+f[i]*mul[i+1][n])%mod;
	cout<<ans<<"\n";
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;while(T--)solve();
	return 0;
}
```
