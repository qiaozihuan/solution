我们首先推导通项，设 $n=\prod_{i=1}^c p_i^{k_i}$，根据组合意义我们有：
$$g(n)=\prod_{i=1}^c f(p_i^{k_i})^{\sigma_0(\frac{n}{p_i^{k_i}})}$$
所以我们对于 $\gcd(n,m)=1$，我们有：
$$g(nm)=g(n)^{\sigma_0(m)}\times g(m)^{\sigma_0(n)}$$
到这里其实已经有一个简单做法了（）

根据 $O(V)-O(1) \gcd$ 的结论，我们将 $n$ 分为 $\mathrm{maxp}(n)\leq\sqrt n$ 和 $\mathrm{maxp}(n)>\sqrt n$，其中 $\mathrm{maxp}(n)$ 表示 $n$ 的最大质因子。对于后者我们单独处理：
$$\sum_{\sqrt n<p\leq n}\sum_{i=1}^{\lfloor\frac{n}{p}\rfloor}g(p)^{\sigma_0(i)}g(i)^2$$
预处理小于 $\sqrt n$ 的 $g$ 随意计算。

对于剩下的数，注意到过程中注意到指数不会大于 $768$ ，我们对不大于 $\sqrt n$ 的质数 $p$ 预处理 $g(p)$ 的光速幂，然后我们搜索 $(n,\mathrm{maxp}(n))$，寻找 $p^k$ 满足 $p>\mathrm{maxp}(n)$ 然后搜索 $(np^k,p)$ 并维护当前 $g(n)$。使用一点光速幂技巧即可 $O(n)$。

tips：此算法同样适用于线性计算 $g(n)=n^n$。
```cpp
#include<cstdio>
#include<cmath>
const int M=1e4+5,M2=5e7+5,mod=1e9+7;
int buf[M*15],*pw1[M],*pw2[M],t[M],*beg=buf;
int n,sqr,sum,top,tot,cnt[M],pri[M],d[M],g[M],mx[M];bool zhi[M2];
int pw[M];double F[M],G[M];
inline int pow(int x,int k){
	return 1ll*pw1[x][k&31]*pw2[x][k>>5]%mod;
}
inline void DFS(int x,int k,int V,int d){
	sum^=V;if(x<=sqr)g[x]=V;
    if(1ll*x*pri[k]>n||k>top)return;
	int len=(x<=sqr?F[x]:G[n/x])/G[pri[k]]+1e-6,*pw=new int[len+2];
	pw[0]=1;pw[1]=V;for(int i=2;i<=len+1;++i)pw[i]=1ll*pw[i-1]*V%mod;
	while(1ll*x*pri[k]<=n&&k<=top){
		const int p=pri[k];
		for(int pk=p,c(2);;++c,pk*=p){
			DFS(x*pk,k+1,1ll*pw[c]*pow(cnt[k]+c-1,d)%mod,d*c);
			if(1ll*x*pk*p>n)break;
		}
		++k;
	}
	delete[]pw;
}
signed main(){
	scanf("%d",&n);sqr=sqrt(n);
	for(int i=1;i<=sqr;++i)F[i]=log(n/i),G[i]=log(i);
	for(int i=1;i<=sqr;++i)for(int x=i;x<=sqr;x+=i)++d[x];
	for(int i=1;i<=sqr;++i)if(mx[i-1]>(mx[i]=d[i]))mx[i]=mx[i-1];
	for(int i=2;i<=n;++i){
		if(!zhi[i]&&i<=sqr){
			pri[++top]=i;cnt[top]=tot;
			for(int x=i,c(1),g(1);x<=n;x*=i,++c){
				++tot;
				pw1[tot]=beg;beg+=32;pw2[tot]=beg;beg+=32;g=1ll*(1ll*x*x+c)%mod*g%mod;
				pw1[tot][0]=1;pw1[tot][1]=g;
				for(int k=2;k<32;++k)pw1[tot][k]=1ll*pw1[tot][k-1]*g%mod;
				pw2[tot][0]=1;pw2[tot][1]=1ll*pw1[tot][31]*g%mod;
				for(int V=pw2[tot][1],k=2;k<32;++k)pw2[tot][k]=1ll*pw2[tot][k-1]*V%mod;
				if(1ll*x*i>n)break;
			}
		}
		for(int j=1;j<=top;++j){
			if(i*pri[j]>n)break;zhi[i*pri[j]]=1;if(!(i%pri[j]))break;
		}
	}
	DFS(1,1,1,1);
	for(int x=sqr+1;x<=n;++x)if(!zhi[x]){
		pw[0]=1;pw[1]=1ll*x*x%mod+1;
        for(int k=2;k<=mx[n/x];++k)pw[k]=1ll*pw[k-1]*pw[1]%mod;
		for(int i=1;x*i<=n;++i){
			sum^=1ll*g[i]*g[i]%mod*pw[d[i]]%mod;
		}
	}
	printf("%d",sum);
}
```
