看我超级乱搞。

#### 思路分析

记遍历到的点为关键点，考虑枚举 $a_i<K$ 以及 $a_i>K$ 的关键点的个数然后算贡献。

那么显然对于有 $i$ 个小于 $K$ 以及 $j$ 个大于 $K$ 的方案数就为 $\frac{(k-1)!(n-k)!(n-i-j-1)!}{(k-1-i)!(n-k-j)!}f_{i,j}$，考虑求出 $f_{i,j}$，即这种情况下那 $i+j$ 个数分别在哪的方案数。

对于每一个询问直接做是 $\log^3 $ 的，空间也一样，考虑预处理出所有 $f_{*,i,j}$。

那么转移式如下：

$$f_{L,i,j-1}\rightarrow f_{*,i,j}$$


$$f_{R,i-1,j}\rightarrow f_{*,i,j}$$


时间复杂度为 $\mathcal{O}((T+n)\log^2 n)$，空间一样。

然后发现空间炸了，大概为 $4\times 10^8$，用 int 存也没用，但是注意到 $i+j\le 20$，所以空间可以除以 $2$，900 MB 极限卡过。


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
#define G(x,k,b) (x*k+b)
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=1e6+10;
const int mod=998244353;
const int inf=1e18;
int T,n,k;
signed dp[N][231];
int id[21][21];
int x[231],y[231]; 
int fact[N],inv[N];
inline int C(int n,int m){
	if (n<0 || m<0 || n<m) return 0;
	return fact[n]*inv[n-m]%mod; 
}
int q_pow(int a,int b){
	int ans=1;
	while (b){
		if (b&1) ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
signed main(){
//	freopen("symmetry.in","r",stdin);
//	freopen("symmetry.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	fact[0]=inv[0]=1;
	F(i,1,N-1) fact[i]=fact[i-1]*i%mod;
	inv[N-1]=q_pow(fact[N-1],mod-2);
	R(i,N-2,1){
		inv[i]=inv[i+1]*(i+1)%mod;
	}
	int num=0;
	F(i,0,20){
		F(j,0,20){
			if (i+j<=20){
				num++;
				x[num]=i,y[num]=j;
				id[i][j]=num;
			}
		}
	}
//	dp[0][0][0]=1;
	F(i,1,N-1){
		int L,R;
		if (i&1){
			L=R=(i/2);
		}
		else{
			L=(i-1)/2;
			R=i/2;
		}
		dp[i][1]=1;
		F(p,0,num){
			int j=x[p],k=y[p];
			if (j+k>20) break; 
			if (k) dp[i][p]+=dp[L][id[j][k-1]];
			if (dp[i][p]>mod) dp[i][p]-=mod;
			if (j) dp[i][p]+=dp[R][id[j-1][k]];
			if (dp[i][p]>mod) dp[i][p]-=mod;
		}
	}
	cin>>T;
	while (T--){
		cin>>n>>k;
		int ans=0;
		F(i,0,20){
			F(j,0,20){
				if (i+j>20) break;
				if (n-i-j-1>=0){
					ans+=dp[n][id[i][j]]*C(k-1,i)%mod*C(n-k,j)%mod*fact[n-i-j-1]%mod;
				} 
			}
		}
		cout<<ans%mod<<'\n';
	}
	return 0;
}
```
