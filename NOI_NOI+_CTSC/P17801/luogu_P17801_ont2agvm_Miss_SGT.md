首先你考虑 $m=0$，那么你考虑容斥。我们设 $ans'_x$ 表示钦定有 $x$ 个位置是下降的，其他不管。那 $ans_k=ans'_k-\sum_{x>k} ans'_x \times \binom{x}{k}$。求 $g$ 就是在原序列从左到右做背包，转移枚举一段下降的，方案数是 $\binom{V}{len}$，预处理组合数容易做到 $O(n^3)$。

离散化之后多记一下每个数属于哪一段应该可以做到四方。这个没有用。

一个关键的 sub 是 $y_i$ 不增，那么我们其实求一段钦定**上升**的方案数是简单的，就是 $\binom{y_r}{len}$。但是我们原题是下降，反过来是**不降**，然后就可能会出现相等的，处理起来不难。然后就可以按 $m=0$ 做了。

最厉害的来了。当我们钦定一段是**下降**的时候，$y$ 其实可以在这个区间内取前缀 $\min$ 的，因为后面的要比前面小，你范围更大没有用。这就和我们上面的 sub 联系起来了。

假如我们要求 $g_{l,r}$ 表示 $[l,r]$ 这个区间下降的方案数，那我们可以在这个区间内做容斥 dp。具体的，对于 $g_{i,j}$ ,枚举 $r>j$，计算 $[j+1,r]$ 不降的方案数，乘上系数 $(-1)^{r-j-1}$，贡献到 $g_{i,r}$。

求出 $g$ 之后我们就可以正常做类似 $m=0$ 的背包了。

最后复杂度是 $O(n^3)$。

::::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=505,mod=998244353;
int T,n,m,V,v[N],a[N],w[N],idx,fac[N],ifac[N],C[N][N];
inline void Mod(int &x){x>=mod?x-=mod:0;}
long long h[N][N],g[N][N],f[N][N],ans[N];
inline int Inv(int x){
	int ans=1;
	for(int y=mod-2;y;y>>=1,x=1ll*x*x%mod) if(y&1) ans=1ll*ans*x%mod;
	return ans;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>m>>V;
		for(int i=1;i<=n;++i) v[i]=V;
		w[idx=1]=V;
		while(m--){
			int x,y;
			cin>>x>>y;
			v[x]=y;
			w[++idx]=y;
		}
		sort(w+1,w+idx+1);
		idx=unique(w+1,w+idx+1)-w-1;
		for(int i=1;i<=n;++i) v[i]=lower_bound(w+1,w+idx+1,v[i])-w;
		
		for(int i=fac[0]=1;i<=n;++i) fac[i]=1ll*fac[i-1]*i%mod;
		for(int i=0;i<=n;++i) ifac[i]=Inv(fac[i]);
		for(int i=C[0][0]=1;i<=n;++i)
		for(int j=C[i][0]=1;j<=i;++j) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
		
		memset(h,0,sizeof(h));
		for(int i=1;i<=idx;++i)
		for(int j=1,mul=1;j<=n;++j){
			mul=1ll*mul*(w[i]-j+1)%mod;
			int c=1ll*mul*ifac[j]%mod;
			for(int k=j;k<=n;++k) h[i][k]+=1ll*c*C[k-1][j-1]%mod;
			h[i][j]%=mod;
		}
	
		memset(g,0,sizeof(g));
		for(int i=1;i<=n;++i){
			a[i-1]=idx;
			for(int j=i;j<=n;++j) a[j]=min(a[j-1],v[j]);
			g[i][i-1]=1;
			for(int j=i-1;j<=n;++j) if(g[i][j]){
				g[i][j]=(g[i][j]%mod+mod)%mod;
				for(int k=j+1;k<=n;++k) g[i][k]+=g[i][j]*h[a[k]][k-j]%mod*(((k-j)&1)?1:-1);
			}
		}
		
		memset(f,0,sizeof(f));
		f[0][0]=1;
		for(int i=0;i<=n;++i)
		for(int j=0;j<=i;++j) if(f[i][j]){
			f[i][j]=(f[i][j]%mod+mod)%mod;
			for(int k=i+1;k<=n;++k) f[k][j+k-i-1]+=f[i][j]*g[i+1][k]%mod;
		}
		for(int i=n-1;~i;--i){
			ans[i]=f[n][i];
			for(int j=i+1;j<n;++j) ans[i]-=ans[j]*C[j][i]%mod;
			ans[i]=(ans[i]%mod+mod)%mod;
		}
		for(int i=0;i<n;++i) cout<<ans[i]<<' ';
		cout<<'\n';
	}
	return 0;
}


```
::::
