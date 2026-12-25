正难则反，考虑求不合法情况。
+ $c_k$：$k$ 确定的次数。
+ $q$：$c_k=0$ 的数量。
+ $s$：$c_k=1$ 的数量。
+ ``__`` 型，即相邻两个都未确定，不合法即两个位置组相同。
+ ``_k`` 型，即相邻只有一个确定，不合法即不确定的位置放与确定相同的组。

定义 $dp_{i,a,b}$ 表示考虑第 $i$ 个位置，前面已经选了 $a$ 种 ``_k`` 型和 $b$ 种 ``__`` 型的方案数，则
$$
dp_{i,a,b}\leftarrow dp_{i-1,a,b}\\
dp_{i,a,b}\leftarrow dp_{i-2,a-1,b}\\
dp_{i,a,b}\leftarrow dp_{i-2,a,b-1}
$$
然后确定放的是哪个组，考虑计算的是选了 $a$ 个 $c_k=1$，$b$ 个 $c_k=0$，对于所有 $c_k=0$ 的组，放在相邻两个空位的方案数即 $\frac{q!}{(q-b)!}$，而 $c_k=1$ 的组是唯一确定的，故贡献为 $1$。然后考虑剩下没有选的 $c_k=0,c_k=1$，随便放即可，则贡献为 $\frac{s+2q-a-2b}{2^{q-b}}$，除以 $2^{q-b}$ 是因为组内两个数交换是同一种方案。于是不合法方案数为
$$
\frac{q!}{(q-b)!}dp_{2n,a,b}\frac{(s+2q-a-2b)}{2^{q-b}}
$$
最后套容斥，答案即为
$$
\sum_{a=0}^s\sum_{b=0}^q(-1)^{a+b}\frac{q!}{(q-b)!}dp_{2n,a,b}\frac{(s+2q-a-2b)}{2^{q-b}}
$$
:::success[Code]
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define first fi
#define second se
using namespace std;
const int p=1e9+7;
const int maxn=101;
int n,a[2*maxn],c[maxn];
int q,s;
int fac[2*maxn],inv[2*maxn];
int qpow(int x,int k){
	int base=1;
	while(k){
		if(k&1) base=base*x%p;
		x=x*x%p;
		k>>=1;
	}
	return base;
}
void init(int n){
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%p;
	inv[n]=qpow(fac[n],p-2);
	for(int i=n;i>=1;i--) inv[i-1]=inv[i]*i%p;
}
int dp[2*maxn][maxn][maxn];
int type[maxn*2];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	int T; cin>>T;
	init(200);
	while(T--){
		cin>>n;
		q=s=0;
		memset(c,0,sizeof(c));
		memset(dp,0,sizeof(dp));
		memset(type,0,sizeof(type));
		for(int i=1;i<=2*n;i++) cin>>a[i],c[a[i]]++;
		for(int i=1;i<=n;i++){
			if(c[i]==0) q++;
			else if(c[i]==1) s++;
		}
		for(int i=1;i<2*n;i++){
			if(!a[i]&&!a[i+1]) type[i]=2;
			else if(!a[i]||!a[i+1]){
				if(a[i]){
					if(c[a[i]]==1) type[i]=1;
				}
				if(a[i+1]){
					if(c[a[i+1]]==1) type[i]=1;
				}
			}
		}
		dp[0][0][0]=dp[1][0][0]=1;
		for(int i=2;i<=2*n;i++){
			for(int a=0;a<=s;a++){
				for(int b=0;b<=q;b++){
					dp[i][a][b]=(dp[i][a][b]+dp[i-1][a][b])%p;
					if(a-1>=0&&type[i-1]==1) dp[i][a][b]=(dp[i-2][a-1][b]+dp[i][a][b])%p;
					if(b-1>=0&&type[i-1]==2) dp[i][a][b]=(dp[i-2][a][b-1]+dp[i][a][b])%p;
				}
			}
		}
		int m=2*q+s;
		int sum=0;
		for(int a=0;a<=s;a++){
			for(int b=0;b<=q;b++){
				int f=1;
				if((a+b)&1) f=-1;
				sum=(sum+f*fac[q]%p*inv[q-b]%p*fac[m-2*b-a]%p*qpow(qpow(2,q-b),p-2)%p*dp[2*n][a][b]%p+p)%p;
			}
		}
		cout<<sum<<endl;
	}
 	return 0;
}
```
:::
