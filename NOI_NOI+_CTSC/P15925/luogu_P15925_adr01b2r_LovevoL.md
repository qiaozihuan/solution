对每个编号是否相邻容斥。

对于完全没出现过的编号，它们其实是相同的，不需要单独考虑。

故设 $f_{i,j,k}$ 表示考虑到第 $i$ 位，已经有 $j$ 个完全没出现过的相邻，$k$ 个出现过一次的相邻的方案数。

这个转移是不需要系数的，原因是编号无异，可以最后再填上去。

考虑转移：

- $i+1$ 和 $i+2$ 位置有一个是空位，一个是出现过一次的位置，则：$f_{i,j,k} \to f_{i+2,j,k+1}$
- $i+1,i+2$ 位置都是空位，则：$f_{i,j,k}\to f_{i+2,j+1,k}$
- 不钦定相等，则有：$f_{i,j,k} \to f_{i+1,j,k}$

然后考虑容斥计算答案。

先记 $c0$ 表示没出现过的数的数量，$c1$ 表示出现过一次的数的数量，$k$ 表示空位的数量，即 $k=c0+c1$

我们枚举出现过一次的数重复的次数 $i$，以及没出现过的数重复的次数 $j$，考虑计算系数。

显然出现过一次的位置，其位置一定是确定的，所以说只需要考虑填没出现过的数。考虑这部分的系数，相当于从 $c0$ 个没出现过的数中选出 $i$ 个然后任意排列，即 $\binom{c0}{i} \times i! = \frac{c0!}{(c0-i)!}$。

然后考虑剩下的数的填法，其实就是一个多重集排列，这部分的方案数为：
$$
\frac{(k-2i-j)!}{2^{c0-i}}
$$
那么我们就有了最终的式子：
$$
\sum_{i=0}^{c0} \sum_{j=0}^{c1} (-1)^{i+j}\times  f_{2n,i,j} \times \frac{c0!}{(c0-i)!} \times \frac{(k-2i-j)!}{2^{c0-i}}
$$
于是我们在 $O(Tn^3)$ 的时间内解决了这道题。

:::success[Code]

给出一份大常代码：

```cpp
#include<bits/stdc++.h>
#define int long long 
#define YUANSHEN ios_base::sync_with_stdio(0);
#define QIDONG cin.tie(0);
#define inf 1e18
#define endl '\n'
#define mod 1000000007
#define frein freopen("introversion.in","r",stdin);
#define freout freopen("introversion.out","w",stdout);
#define pii pair<int,int>
using namespace std;
const int maxn=2e2+10;

int cnt[maxn],T,n,a[maxn],f[maxn][maxn][maxn],c1,c0,fac[maxn],pw[maxn],pwinv[maxn],inv[maxn],h[maxn],k=0;

void Add(int &x,int y){x=(x+y>=mod)?(x+y-mod):(x+y);}

int qpow(int a,int x){
	int res=1;
	for(;x;x>>=1,a=a*a%mod)if(x&1)res=res*a%mod;
	return res;
}

void Init(){
	pwinv[0]=fac[0]=pw[0]=inv[0]=1;
	for(int i=1;i<maxn;i++)fac[i]=fac[i-1]*i%mod;
	for(int i=1;i<maxn;i++)pw[i]=pw[i-1]*2%mod;
	pwinv[maxn-1]=qpow(pw[maxn-1],mod-2);
	inv[maxn-1]=qpow(fac[maxn-1],mod-2);
	for(int i=maxn-2;i;i--)pwinv[i]=pwinv[i+1]*2%mod;
	for(int i=maxn-2;i;i--)inv[i]=inv[i+1]*(i+1)%mod;
}

void SolveDP(){
	f[0][0][0]=1;
	for(int i=0;i<=(n<<1);i++)
		for(int j=0;j<=(n<<1);j++)
			for(int k=0;k<=(n<<1);k++){
				Add(f[i+1][j][k],f[i][j][k]);
				if(i+2>(n<<1))continue;
				if(h[i+1]+h[i+2]==1)Add(f[i+2][j][k+1],f[i][j][k]);
				else if(h[i+1]+h[i+2]==0)Add(f[i+2][j+1][k],f[i][j][k]);
			}
}

void Read(){
	cin>>n;
	for(int i=1;i<=(n<<1);i++)
		cin>>a[i],cnt[a[i]]++,k+=(a[i]==0);
	for(int i=1;i<=n;i++)
		c1+=(cnt[i]==1),c0+=(cnt[i]==0);
	for(int i=1;i<=(n<<1);i++)
		if(a[i]==0)h[i]=0;
		else if(cnt[a[i]]==1)h[i]=1; 
		else if(cnt[a[i]]==2)h[i]=inf;
}

void SolveRC(){
	int ans=0;
	for(int i=0;i<=c0;i++)
		for(int j=0;j<=c1;j++)
			if((i+j)&1)ans=(ans-f[n<<1][i][j]*fac[c0]%mod*inv[c0-i]%mod*fac[k-(i<<1)-j]%mod*pwinv[c0-i]%mod+mod)%mod;
			else ans=(ans+f[n<<1][i][j]*fac[c0]%mod*inv[c0-i]%mod*fac[k-(i<<1)-j]%mod*pwinv[c0-i]%mod+mod)%mod;
	cout<<ans<<endl;
}

void Clear(){
	memset(f,0,sizeof(f));	
	memset(cnt,0,sizeof(cnt));
	memset(h,0,sizeof(h));
	c1=c0=k=0;
}

void Solve(){Read(),SolveDP(),SolveRC(),Clear();}

signed main(){
	YUANSHEN QIDONG
//	frein freout
	cin>>T;
	Init();
	while(T--)Solve();
	return 0;
}
```

:::
