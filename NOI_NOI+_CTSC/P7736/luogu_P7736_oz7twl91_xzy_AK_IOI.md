#### 思路分析

看到 DAG 上无交路径，会想到 LGV 引理。并且答案相当于偶数个交点的路径减去奇数个交点的路径，形如 LGV 中的 $(-1)^{{\rm inv}(p)}$。


于是我们大胆猜测，答案就是 LGV 所求出来的值，说明一下为什么是对的：首先对于两条路径 $(1,i) \rightarrow (k,p_i)$ 和 $(1,j) \leftarrow (k,p_j)$，不妨假设 $i<j$，当 $p_i<p_j$ 时，会发现无论中间怎么选取，交点数永远为偶数，这是因为如果存在交点，则相当于把当前两点的大小关系交换，由于最终 $p_i<p_j$，则说明交换次数一定为偶数，反之当 $p_i>p_j$ 时则有路径交点一定为奇数。


把所有 $i,j$ 都枚举一遍，则可以说明 ${\rm inv}(p)$ 的奇偶性和路径交点的奇偶性相同，因为有底数 $-1$，则说明偶数的贡献为正，奇数的贡献为负，则正好就是答案。


至于求 $(1,i)\rightarrow (k,j)$ 的路径条数，这是简单的，用一个 dp 即可解决，时间复杂度为 $\mathcal{O}(n^4)$，可以通过。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define G(x,k,b) (x*k+b)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=210;
const int M=2e4+10;
const int mod=998244353;
int T,k;
int num[N],n,m[N];
int a,b;
int lgv[N][N];
vector<int>vec[N][N];
int dp[2][N][N];//考虑到第i层，现在在第j个点，是从第p个点出发的方案数
int guass(int m){
	int w=1;
	F(i,1,m){
		F(j,i+1,m) if (lgv[j][i]) swap(lgv[i],lgv[j]),w*=-1;
		F(j,i+1,m){
			while (lgv[i][i]){
				int x=lgv[j][i]/lgv[i][i];
				F(k,i,m){
					lgv[j][k]-=x*lgv[i][k];
					lgv[j][k]=(lgv[j][k]%mod+mod)%mod;
				}
				swap(lgv[i],lgv[j]);
				w*=-1;
			}
			swap(lgv[i],lgv[j]);
			w*=-1;
		}
	}
	F(i,1,m) w=w*lgv[i][i]%mod;
	return (w%mod+mod)%mod;
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T;
	while (T--){
		cin>>k;
		F(i,1,k) cin>>num[i];
		F(i,1,k-1) cin>>m[i];
		F(i,1,k-1){
			F(j,1,num[i]) vec[i][j].clear();
			F(j,1,m[i]){
				cin>>a>>b;
				vec[i][a].pu(b);
			}
		}
		memset(dp,0,sizeof dp);
		int now=0;
		n=num[1];
		F(i,1,n) dp[0][i][i]=1;
		F(i,1,k-1){
			memset(dp[!now],0,sizeof dp[!now]);
			F(j,1,num[i]){
				F(p,1,n){
					F(o,0,(int)vec[i][j].size()-1){
						int v=vec[i][j][o];
						dp[!now][v][p]+=dp[now][j][p];
						if (dp[!now][v][p]>mod) dp[!now][v][p]-=mod;
					}
				}
			}
			now=(!now);
		}
		F(i,1,n){
			F(j,1,n) lgv[i][j]=dp[now][i][j];
		}
		cout<<guass(n)<<'\n';
	}
	return 0;
}
```
