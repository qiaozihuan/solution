$O(n\log n)$ 做法。~~感觉跟 noip2025t4 有点像。~~

先让 $a_i$ 变成 $a$ 的后缀 $\min$，那么 $a$ 单调不降，认为 $n,a_i$ 同阶。

朴素的 dp 没什么前途。可以想到这样一个做法：枚举 $b_n$，那么 $b_i$ 都是 $b_n$ 的因数，那么可以把整个序列分成 $O(d(n))$ 段（$d(n)$ 表示 $n$ 的约数个数），每段能填哪些数是固定的。设 $l_i$ 表示第 $i$ 段的长度，$f_{i,j}$ 表示第 $i$ 段的最后一个数填了 $j$ 的方案数。考虑 $f_{i-1,j}$ 如何转移到 $f_{i,k}$，发现可以每个质因子独立计算：对于 $p$，设 $k$ 比 $j$ 多 $x$ 个 $p$，方案数要乘上 $\binom{l_i+x-1}{x}$。

这样复杂度是 $\sum_{i=1}^n d^3(n)$，这个好像是 $\Theta(n\log^7n)$ 的，当然常数极小。并且写成枚举 $k$，再在它的因数里枚举 $j$ 可以变成 $\Theta(n\log^5 n)$ 之类的东西。也可以用高维前缀和优化，但看起来不太能过。

假设 $2a_1\ge a_n$，发现此时枚举 $b_n$ 后序列只会分成 $2$ 段，并且除了 $b_n$ 以外的所有因数都可以任意填，（然后枚举 $b_0$？）可以轻松算出答案。这启示我们把序列分成若干段，每段满足 $2a_l\ge a_r$，这样可以快速转移。对于 $a_l$ 贪心找到最大的 $r$ 即可完成分段。注意到此时 $\sum a_r$ 是 $O(n)$ 的，也就是说直接枚举 $b_r$ 和 $b_{l-1}$ 复杂度就很好。不过我们希望枚举完能快速算答案，那可以把 $b_r$ 的质因数分解搞出来以后 dfs 出 $b_{l-1}$，在 dfs 的过程中算出系数即可，时间复杂度 $O(n\log n)$。

具体的系数就是先假设 $[l,r]$ 没有限制，然后再把所有质因数都放在了某个满足 $a_m<b_r$ 的 $m$ 前的方案减掉即可。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=998244353,N=2e5,m=N+20;
int n,a[N+5],f[N+5],g[N+5],minp[N+5],pr[114514],cnt,tot,p[55],k[55];
ll fac[N+50],inv[N+50];
bitset<N+5> vis;
ll C(int n,int m){
//	cerr<<n<<' '<<m<<'\n';
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
ll invC(int n,int m){
	return inv[n]*fac[m]%mod*fac[n-m]%mod;
}
ll Pow(ll x,int y){
	ll res=1;
	for(;y;y>>=1,x=x*x%mod)
		if(y&1)
			res=res*x%mod;
	return res;
}
void dfs(int milkdragon,int u,int v,ll s1,ll s2,int x,int val,bool flg){
	if(milkdragon>tot){
//		cout<<x<<' '<<val<<' '<<s1<<' '<<s2<<'\n';
		g[x]=(g[x]+f[val]*(s2-(flg?0:s1)))%mod;
		return ;
	}
	int now=1;
	for(int i=1;i<=k[milkdragon];i++) now*=p[milkdragon];
	for(int i=0;i<=k[milkdragon];i++){
		if(u) s1=s1*C(u+i-1,i)%mod;
		s2=s2*C(v+i-1,i)%mod;
		dfs(milkdragon+1,u,v,s1,s2,x,val*now,flg&(i==0));
		if(u) s1=s1*invC(u+i-1,i)%mod;
		s2=s2*invC(v+i-1,i)%mod;
		now/=p[milkdragon];
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	fac[0]=1;
	for(int i=1;i<=m;i++) fac[i]=fac[i-1]*i%mod;
	inv[m]=Pow(fac[m],mod-2);
	for(int i=m-1;~i;i--) inv[i]=inv[i+1]*(i+1)%mod;
	for(int i=2;i<=N;i++){
		if(!vis[i]) pr[++cnt]=i,minp[i]=i;
		for(int j=1;pr[j]*i<=N;j++){
			vis[i*pr[j]]=1,minp[i*pr[j]]=pr[j];
			if(i%pr[j]==0) break;
		}
	}
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	a[n+1]=INT_MAX;
	for(int i=n;i;i--) a[i]=min(a[i],a[i+1]);
	for(int i=1;i<=a[1];i++) f[i]=1;
	for(int l=2,r;l<=n;l=r+1){
		for(r=l+1;a[r]<=a[l]*2;r++);r--;
		memset(g,0,sizeof(g));
		for(int i=1,j=l;i<=a[r];i++){
			while(a[j]<i) j++;
			int x=i;tot=0;
			for(int v=minp[x];v;v=minp[x]){
				p[++tot]=v,k[tot]=0;
				while(x%v==0) k[tot]++,x/=v;
			}
			dfs(1,j-l,r-l+1,j>l,1,i,1,1);
		}
		memcpy(f,g,sizeof(f));
	}
	int ans=0;
	for(int i=1;i<=N;i++) ans=(ans+f[i])%mod;
	cout<<(ans+mod)%mod<<'\n';
	return 0;
}
```
