好题！

#### 思路分析

给一种 $type=2$ 和题解不同的做法。

我们先做 $type=1$，首先你会发现一个数不可能被钦定 $2$ 次，不难想到贪心，我们肯定是从小到大钦定每个数，将它们移到原来的位置上，容易发现，**不需要**移动的数即为所有前缀最大值。



这里记录前缀最小值的个数，这与前缀最大值是等价的。考虑排列 dp 经典解法，设 $f_{i,j,k}$ 为前 $i$ 个数，第 $i$ 个数在前 $i$ 个数内排名为 $j$，前 $i$ 个数中前缀最小值的个数为 $k$。


状态转移方程显然：

$$f_{i,j,k}=\sum f_{i-1,p,k-[j=1]}$$

可以用滚动数组与前缀和优化，时间复杂度 $\mathcal{O(n^3)}$，空间复杂度 $\mathcal{O(n^2)}$。


来看 $type=2$，还是先想对于一个确定的排列答案为多少，容易发现是其所有循环同构中答案的最小值。可以转换**不需要**移动的数为其所有循环同构前缀最大值的个数的**最大值**，那么它应等于 $n-k$。

下面把前缀最大值转为后缀最小值，因为是排列，所以这两个东西是一样的。


考虑把数从小到大插入，并记录以每个位置为开头后缀最小值的个数。


设你现在加到了这样一个状态：


$$...xa....$$


$x$ 为你现在要插的位置，$a$ 为以 $x$ 后一个数为开头后缀最小值的个数，则以 $x$ 为开头后缀最小值的个数应为 $a$，原来的 $a$ 应 $+1$，那么你发现这次操作实际上就相当于往 $a$ 后加了一个 $a+1$。

由于是圆排列，你每次钦定在序列末尾不能插数，则每次插数后后缀最小值的个数所产生的序列会变成如下序列：


$$a(a+1)b(b+1)...c(c+1)d(d+1)$$

括号内的数代表你能插的数。

你会发现这样还是不好计数，考虑将它映射到树上，具体地，设你现在的序列如下：

$$123453423422$$


它所产生的树则为：


![](https://cdn.luogu.com.cn/upload/image_hosting/3df1qsy3.png)


考虑在这棵树上面**从下至上**进行 dp，具体地，设 $dp_{i,j}$ 为现在根节点深度为 $i$，且其子树大小为 $j$。

考虑怎么转移，我们在加入其儿子时**从右至左**加入，那么我们可以得到其转移方程为：


$$dp_{i,j}=\sum dp_{i,j-p} \times \binom{j-2}{j-p-1} \times dp_{i+1,p}(i \le k-1)$$

初始值 $dp_{i,1}=1(i \le k)$。

注意这里我们这里只能保证树的深度，即答案小于等于 $k$，所以我们做两次 dp，用 $k$ 的答案减掉 $k-1$ 的就可以了。

时间复杂度 $\mathcal{O(n^3)}$，空间复杂度 $\mathcal{O(n^2)}$。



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
#define ins insert
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define mes(a,b) memset(a,b,sizeof a)
const int N=5e2+10;
const int mod=1e9+7;
int dp[N][N];
int n,k,type;
int fact[N],inv[N];
int f[2][N][N];
int sum[N];
int C(int n,int m){
	if (n<0 || m<0 || n<m) return 0;
	return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
int q_pow(int a,int b){
	int ans=1;
	while (b){
		if (b&1) ans=ans*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return ans;
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	fact[0]=inv[0]=1;
	F(i,1,N-7) fact[i]=fact[i-1]*i%mod,inv[i]=q_pow(fact[i],mod-2);
	cin>>n>>k>>type;
	if (type==2){
		k=n-k;//统计的是不需要操作的数，所以k<-n-k
		dp[k][1]=1;
		R(i,k-1,1){
			dp[i][1]=1;
			F(j,2,n){
				F(p,1,j-1){
					dp[i][j]+=dp[i][j-p]*C(j-2,j-p-1)%mod*dp[i+1][p]%mod;
					dp[i][j]%=mod;
				}
			}
		}
		int ans=dp[1][n];
		memset(dp,0,sizeof dp);
		k--;
		dp[k][1]=1;
		R(i,k-1,1){
			dp[i][1]=1;
			F(j,2,n){
				F(p,1,j-1){
					dp[i][j]+=dp[i][j-p]*C(j-2,j-p-1)%mod*dp[i+1][p]%mod;
					dp[i][j]%=mod;
				}
			}
		}
		ans-=dp[1][n];
		ans=(ans%mod+mod)%mod;
		cout<<ans;
	}
	else{
		k=n-k;
		int now=1;
		f[0][1][1]=1;
		F(i,2,n){
			memset(f[now],0,sizeof f[now]);
			memset(sum,0,sizeof sum);
			F(o,1,i){
				F(p,1,i-1) sum[o]+=f[!now][p][o],sum[o]%=mod;
			}
			F(j,1,i){
				F(o,1,i){
					if (j==1) f[now][j][o]+=sum[o-1];
					else f[now][j][o]+=sum[o];
					f[now][j][o]%=mod;
				}
			}
			now=(!now);
		}
		int ans=0;
		F(i,1,n) ans+=f[!now][i][k];
		ans%=mod;
		cout<<ans;
	}
	return 0;
}
```
