数论好题。

考虑拆贡献，对于每一个质数 $p$，发现 $p^q|\text{lcm}(i_1,i_2,\ldots i_K)$ 的方案数为 $n^K -\left(n-\left\lfloor\dfrac{n}{p^q}\right\rfloor\right)^K$，我们记为 $f_p(q)$。

$$ans=\prod_{p\in\text{prime}}^{n}p^{\sum_{i=1}^{\left\lfloor\log_p(n)\right\rfloor}f_p(i)}$$

我们可以在线性筛时预处理出所有 $p^q$ 中的 $p$，我们记 $g(p^q)=p$。

$$ans=\prod_{i=1}^{n}g(i)^{n^K-\left(n-\left\lfloor\frac{n}{i}\right\rfloor\right)^K}$$

直接整除分块即可做到 $O(n+T\sqrt{n}\log n)$，可以通过本题，最大点 $\texttt{1.11 s}$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 1000005
#define Mod 998244353
#define pMod 998244352
#define ppMod 402653184
int Pow(int x,int y,int m){
	int ans=1;
	while(y){
		if(y&1){
			ans=1ll*ans*x%m;
		}
		x=1ll*x*x%m;
		y>>=1;
	}
	return ans;
}
bool vis[MAXN];
vector<int> prime;
int a[MAXN],f[MAXN],g[MAXN];
void init(){
	vis[0]=vis[1]=1;
	For(i,2,1000000){
		if(!vis[i]){
			prime.push_back(i);
			a[i]=i;
		}
		for(int p:prime){
			int x=i*p;
			if(x>1000000) break;
			vis[x]=1;
			if(i%p==0){
				a[x]=a[i];
				break;
			}
		}
	}
	For(i,1,1000000){
		if(a[i]==0){
			a[i]=1;
		}
	}
	f[0]=1;
	For(i,1,1000000){
		f[i]=1ll*f[i-1]*a[i]%Mod;
	}
	g[1000000]=Pow(f[1000000],Mod-2,Mod);
	dFor(i,999999,0){
		g[i]=1ll*g[i+1]*a[i+1]%Mod;
	}
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	init();
	int T;
	cin>>T;
	while(T--){
		int n;
		string s;
		cin>>n>>s;
		int m=s.size(),k=0;
		bool flag=0;
		For(i,0,m-1){
			long long t=1ll*k*10+s[i]-'0';
			if(t>=ppMod) flag=1;
			k=t%ppMod;
		}
		if(flag){
			k+=ppMod;
		}
		int ans=1,all=Pow(n,k,pMod)+pMod;
		for(int i=1;i<=n;){
			int x=n/i;
			int j=n/x;
			ans=1ll*ans*Pow(1ll*f[j]*g[i-1]%Mod,all-Pow(n-x,k,pMod),Mod)%Mod;
			i=j+1;
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
:::
