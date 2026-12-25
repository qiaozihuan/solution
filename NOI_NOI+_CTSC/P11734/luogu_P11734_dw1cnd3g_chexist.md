前置 [[ABC213G] Connectivity 2](https://www.luogu.com.cn/problem/AT_abc213_g)。

这题虽然不要求连通，但是你无法知道点集为 $S$ 的连通块数量，所以要先算出连通的方案数。

同样的，设 $[x^S]F(x)$ 表示点集为 $S$ 的连通生成子图个数，$[x^S]G(x)$ 表示点集为 $S$ 的生成子图个数。套用上面结论，$F(x)=\ln G(x)$，则点集为 $S$ 且连通块数为 $k$ 的生成子图个数为 $[x^S]\dfrac{F^k(x)}{k!}$，这道题中要算的就是 $[x^U]\sum_{k=0}^{+\infty}F^k(x)=[x^U]\dfrac{1}{1-F(x)}$，直接求逆即可。时间复杂度 $O(2^nn^2)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define gt __builtin_popcount
const int N=1<<20,P=998244353;
int n,m,x,y,t,f[N],g[N],F[21][N],G[21][N],H[N];
int qpow(ll a,int b){
	ll s=1;
	while(b){
		if(b%2)s=s*a%P;
		a=a*a%P,b/=2;
	}
	return s;
}
void fwt(int*f,int t,int op){for(int l=1;l<m;l<<=1)for(int p=t*(l<<1);p<m;p+=l<<1)for(int i=p;i<p+l;i++)(f[i+l]+=op*f[i])%=P;}
void ln(int*f,int*g,int n){
	int m=1<<n;
	for(int s=0;s<m;s++)F[gt(s)][s]=f[s];
	for(int i=0;i<=n;i++)fwt(F[i],0,1);
	for(int i=1;i<=n;i++){
		fwt(G[i],1,-1);
		for(int s=0;s<m;s++){
			H[s]=0;
			if(gt(s)==i)H[s]=g[s]=(f[s]-G[i][s])%P;
		}
		fwt(H,1,1);
		for(int j=0;i+j<=n;j++)for(int s=0;s<m;s++)G[i+j][s]=(G[i+j][s]+1ll*H[s]*F[j][s])%P;
	}
}
void inv(int*f,int*g,int n){
	int m=1<<n;
	for(int i=0;i<=n;i++)for(int s=0;s<m;s++)F[i][s]=G[i][s]=0;
	for(int s=0;s<m;s++)F[gt(s)][s]=f[s];
	for(int i=0;i<=n;i++)fwt(F[i],0,1);
	G[0][0]=t=qpow(f[0],P-2);
	fwt(G[0],0,1);
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++)for(int s=0;s<m;s++)G[i][s]=(G[i][s]-1ll*F[i-j][s]*G[j][s])%P;
		for(int s=0;s<m;s++)G[i][s]=1ll*G[i][s]*t%P;
	}
	for(int i=0;i<=n;i++)fwt(G[i],0,-1);
	for(int s=0;s<m;s++)g[s]=G[gt(s)][s];
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>x>>y;
		f[(1<<x-1)|(1<<y-1)]++;
	}
	m=1<<n;
	fwt(f,0,1);
	for(int s=0;s<m;s++)f[s]=qpow(2,f[s]);
	ln(f,g,n);
	g[0]--;
	for(int s=0;s<m;s++)g[s]=-g[s];
	inv(g,f,n);
	cout<<(f[m-1]+P)%P;
}
```
:::
