#### 思路分析

考场上没时间写了，补了一下。


首先有一个性质，在选择了行和列的集合 $(S,T)$ 后，将选择的所有单元格都赋值为 0，这样得到的不美观度一定是最小的，当然赋为 1 也一样，这里简要证一下。这样赋值一定能使所选集合内的格子无法对答案产生贡献，因为选后一定会有三个 0 ，不满足限制。

这样其实集合 $(S,T)$ 的答案就是四个格点都不在集合内的满足限制的方案数，然后由于要枚举所有集合，那么一个集合的补集也一定会被枚举，这样对于每个集合 $(S,T)$ ，求四个格点都**在**集合内的满足限制的方案数即可。

发现统计答案一定省不了枚举集合，考虑状压 dp，具体的，设 $dp_{S,T}$ 为选择集合 $(S,T)$ 的贡献，考虑怎么转移，我们找出 $(a,b) \in S$ 的一组 $(a,b)$，这显然是可以 $O(1)$ 的，取两次 lowbit 就可以。

再设 $f_{a,b,U}$ 为 $(c,d) \in U$ 且满足限制的四元组 $(a,b,c,d)$ 的数量，那么我们可以写出状态转移方程如下：

$$dp_{S,T}=dp_{S-a,T}+dp_{S-b,T}-dp_{S-a-b,T}+f_{a,b,T}+f_{b,a,T}$$

注意这里用了一个容斥，考虑 $f$ 怎么转移，类似的，设 $g_{a,b,c,d}$ 为四元组 $(a,b,c,d)$ 是否满足限制，是则为 1，反之为 0，这显然可以直接枚举。那么状态转移方程为：

$$f_{a,b,U}=f_{a,b,U-i}+f_{a,b,U-j}-f_{a,b,U-i-j}+g_{a,b,i,j}+g_{a,b,j,i}$$

$dp,f$ 的初始值全设为 0 即可。

时间复杂度 $O(Tn^2m^2 + T2^{n+m})$ ，可以通过。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ull unsigned long long
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=13;
const int inf=1e18;
int T;
int dp[1<<N][1<<N];
int f[N][N][1<<N];
int g[N][N][N][N];
int n,m,kk;
int c[N][N];
int num[N*N*N*N+1];
int pre[1<<N];
ull q_pow(ull a,int b){
	ull ans=1;
	while (b){
		if (b&1) ans*=(ull)a;
		a=a*a;
		b>>=1;
	}
	return ans;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	F(i,0,13) pre[1<<i]=i;
	cin>>T;
	while (T--){
		cin>>n>>m>>kk;
		F(i,0,n-1) F(j,0,m-1) cin>>c[i][j];
		memset(g,0,sizeof g);
		memset(f,0,sizeof f);
		F(i,0,(1<<n)-1) F(j,0,(1<<m)-1) dp[i][j]=0;
		memset(num,0,sizeof num);
		F(i,0,n-1){
			F(j,i,n-1){
				F(p,0,m-1){
					F(o,p,m-1){
						if (c[i][p]==c[j][o] && c[j][p]==c[i][o] && c[i][p]!=c[i][o]){
							g[i][j][p][o]=1;
						}
					}
				}
			}
		}
		F(i,0,n-1){
			F(j,0,n-1){
				F(k,1,(1<<m)-1){
					int p=lowb(k);
					if (p==k) continue;
					int q=k-p;
					int o=lowb(q);
					f[i][j][k]=f[i][j][k-p]+f[i][j][k-o]-f[i][j][k-p-o]+g[i][j][pre[p]][pre[o]]+g[i][j][pre[o]][pre[p]];
				}
			} 
		}
		F(i,1,(1<<n)-1){
			F(j,1,(1<<m)-1){
				int p=lowb(i);
				if (p==i) continue;
				int q=i-p;
				int o=lowb(q);
				dp[i][j]=dp[i-o][j]+dp[i-p][j]-dp[i-o-p][j]+f[pre[p]][pre[o]][j]+f[pre[o]][pre[p]][j];
				
			}
		}
		F(i,0,(1<<n)-1) F(j,0,(1<<m)-1) num[dp[i][j]]++;
		ull ans=0;
		F(i,0,n*m*n*m){
			ans+=q_pow((ull)num[i],kk);
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
