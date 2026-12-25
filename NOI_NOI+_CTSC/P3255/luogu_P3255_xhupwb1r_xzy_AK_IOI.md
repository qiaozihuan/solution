#### 思路分析

比较简单的排列 dp 计数。

发现有一个高度的限制，并且只和高度大于它的山有关，考虑把山从大到小插入序列。


但是这里还有一个关键字的限制，为了计算便利，对于高度相同的山，我们应该按关键字从小到大插入。

设现在插入到第 $i$ 座山，第 $1 \sim i$  座山中有 $j$ 座与它高度相同，那么我们知道第 $i$ 座山最远能摆到的位置，即它前面山的数量为 $\min(i-j,x_i-1)+j-1$。那么比较显然的，这座山能放的位置有 $\min(i-j,x_i-1)+j$ 个。所以第一问的答案即为 $\prod\limits_{i=1}^{n} \min(i-j,x_i-1)+j$。


第二问我们也用类似的方法处理，但是我们把一个一个插改为一次插入所有高度相同的山，设现在考虑到的高度为 $H$，$\sum\limits_{i=1}^{n} [h_i <H] =j$，则这个高度的答案为对于 $j+1$ 个空，每个空内插入的山的数量构成的序列有多少种**合法**可能性，合法即为存在一种插入顺序可以构成这个序列。

不妨考虑 dp，具体地，设 $dp_{i,j}$ 为插入到第 $i$ 个空，$1 \sim i$ 个空内插入的山还有 $j$ 个剩余，设 $cnt_i$ 为插完第 $i$ 个空必须要被插入的山的数量，则转移方程为：

- $$dp_{i+1,j-cnt_i+p} \leftarrow dp_{i+1,j-cnt_i+p}+dp_{i,j}$$


容易用前缀和优化做到 $\mathcal{O}(n^2)$。


#### 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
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
const int N=3e3+10;
const int mod=2011;
struct node{
	int h,x;
}a[N];
vector<int>vec[N];
int v[N];
int dp[N][N];
int cnt[N];
int fact[N],inv[N];
int s[N];
int n,td,ans1=1,ans2=1;
bool cmp(node a,node b){
	if (a.h==b.h) return a.x<b.x;
	return a.h>b.h;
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
int C(int n,int m){
	if (m>n || n<0 || m<0) return 0;
	return fact[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n;
	inv[0]=fact[0]=1;
	F(i,1,N-7) fact[i]=fact[i-1]*i%mod,inv[i]=q_pow(fact[i],mod-2);
	F(i,1,n) cin>>a[i].h>>a[i].x,td++,v[td]=a[i].h;
	sort(v+1,v+1+td);
	sort(a+1,a+1+n,cmp);
	td=unique(v+1,v+1+td)-v-1;
	F(i,1,n) a[i].h=lower_bound(v+1,v+1+td,a[i].h)-v,vec[a[i].h].pu(a[i].x);
	int g=1;
//	F(i,1,n) cout<<a[i].h<<' '<<a[i].x<<'\n';
	F(i,1,n){
		if (a[i-1].h==a[i].h) g++;
		else g=1;
//		cout<<min(i-g,a[i].x-1)+g<<'\n';
		ans1=ans1*(min(i-g,a[i].x-1)+g)%mod;
	}
	cout<<ans1<<' ';
	int now=0;
	R(i,n,1){
		F(j,0,n) cnt[j]=0;
		F(j,0,(int)vec[i].size()-1) cnt[min(now,vec[i][j]-1)]++;
		int tot=(int)vec[i].size();
		F(j,0,now) F(k,0,tot) dp[j][k]=0;
		F(k,0,tot) dp[0][k]=1;
		F(k,0,tot) s[k]=0;
//		cout<<i<<' '<<now<<'\n';
		F(j,0,now){
			dp[j][0]+=s[0];
			dp[j][0]%=mod;
			F(k,1,tot) s[k]+=s[k-1],s[k]%=mod,dp[j][k]+=s[k],dp[j][k]%=mod;
			F(k,0,tot) s[k]=0;
			F(k,0,tot){
//				cout<<dp[j][k]<<' '<<j<<' '<<k<<'\n';
//				if (j==now && k==0)cout<<dp[j][k]<<'\n';
//				F(p,0,tot){
				if (k-cnt[j]>=0) s[k-cnt[j]]+=dp[j][k],s[k-cnt[j]]%=mod;
//				}
			}
		}
		ans2=ans2*dp[now][cnt[now]]%mod;
		now+=(int)vec[i].size();
	}
	cout<<ans2;
	return 0;
} 
```
