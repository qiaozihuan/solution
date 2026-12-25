写一篇子集卷积 exp 的题解（虽然好像那种方法是更简单的 exp。。）。

如果 $i$ 奶牛对 $j$ 物品的喜欢值低于 $i$ 物品的，那么连边 $i\to j$。考虑置换分解为循环，就是求原图的环划分方案数。

先 dp 求出环的方案数 $g_S$。然后求出 $f=\exp g$（这是 exp 的组合意义；并且 exp 的阶乘是去除无交并的顺序而非 EGF 的重分配标号，所以无需把集合幂级数乘上 $\frac{1}{n!}$ 系数），最后把给出的集合两部分答案相乘即可。

比较麻烦的一点是 exp 过程中会产生分数，而这道题还不是求模意义下的答案，并且答案还比较大（$>2\times 10^9$），所以还得用两个模数 CRT 合并一下答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[19][19],n,p[19],ip[19];
int qp(int a,int b,int mod){
	if(b==0)return 1;
	int T=qp(a,b>>1,mod);T=T*T%mod;
	if(b&1)return a*T%mod;
	return T;
}
struct solver{
	int mod;
	int f[19][(1<<18)+5],g[19][(1<<18)+5],h[19][(1<<18)+5];
	int c[2][2],ic[2][2];
	void fwt(int a[],int tp){
		for(int mid=1;mid<(1<<n);mid<<=1){
			for(int j=0;j<(1<<n);j+=(mid<<1)){
				for(int k=0;k<mid;k++){
					if(tp==1)a[j+k+mid]+=a[j+k];
					else a[j+k+mid]+=mod-a[j+k];
					if(a[j+k+mid]>=mod)a[j+k+mid]-=mod;
				}
			}
		}
	}
	int cur[(1<<18)+5],inv[20],t[(1<<18)+5];
	void Exp(){
		for(int i=0;i<=n;i++)for(int j=0;j<(1<<n);j++)g[i][j]=g[i][j]*i%mod;
		for(int i=0;i<=n;i++){
			if(i)for(int j=0;j<(1<<n);j++)h[i][j]=h[i][j]*inv[i]%mod;
			else for(int j=0;j<(1<<n);j++)h[i][j]=1;
			for(int j=0;j<=n-i;j++)for(int k=0;k<(1<<n);k++)if(g[j][k])(h[i+j][k]+=h[i][k]*g[j][k])%=mod;
		}
	}
	void predo(){
		c[0][0]=1,c[0][1]=0,c[1][0]=1,c[1][1]=1;
		ic[0][0]=1,ic[0][1]=0,ic[1][0]=mod-1,ic[1][1]=1;
		for(int i=1;i<=n;i++)f[i][(1<<i-1)]=1,inv[i]=qp(i,mod-2,mod);
		for(int S=1;S<(1<<n);S++){
			for(int j=1;j<=n;j++){
				if(!f[j][S])continue;
				int p=__lg(S&(-S))+1;
				for(int k=p;k<=n;k++){
					if(a[j][k]&&p==k)g[__builtin_popcount(S)][S]+=f[j][S];
					if(a[j][k]&&!(S&(1<<k-1)))(f[k][S|(1<<k-1)]+=f[j][S]);
				}
			}
		}
		for(int i=1;i<=n;i++)fwt(g[i],1);
		Exp();
		for(int j=0;j<=n;j++)fwt(h[j],-1);
	}
	int getans(string s){
		int S=0,U=(1<<n)-1;
		for(int i=0;i<n;i++)if(s[i]=='H')S+=(1<<i);
		int L=__builtin_popcount(S);
		return h[L][S]*h[n-L][U-S]%mod;
	}
}T1,T2;
#define Int __int128
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)cin>>ip[j];
		for(int j=1;j<=n;j++)p[ip[j]]=j;
		for(int j=1;j<=n;j++)if(p[j]<=p[i])a[i][j]=1;
	}
	T1.mod=998244353,T2.mod=1e9+7;
	T1.predo(),T2.predo();
	int q;cin>>q;
	Int Mod=T1.mod*T2.mod;
	Int K1=T2.mod*qp(T2.mod,T1.mod-2,T1.mod),K2=T1.mod*qp(T1.mod,T2.mod-2,T2.mod);
	while(q--){
		string s;cin>>s;
		int r1=T1.getans(s),r2=T2.getans(s);
		Int ans=(K1*r1%Mod+K2*r2%Mod)%Mod;
		int Ans=ans;
		cout<<Ans<<"\n";
	}
	return 0;
}

```
