### 简要题意

有 $m$ 种物品，每种物品有 $k_i$ 个，且这 $k_i$ 个物品相互区分。每次会从这 $s=\sum\limits_{i=1}^m k_i$ 个物品随机选出 $2n$ 个，然后贪心配对，使分出的 $n$ 个不同配对尽可能少，求不同配对期望乘以 $\binom{s}{2n}$ 对 $998244353$ 取模后的结果。

### 思路

简单的卷积优化组合的题目。

容易看出如果贪心地取不同配对数其实就是个数的奇数的物品种类数 $\div 2$。

这个 $\binom{s}{2n}$ 就是总方案数，让总方案数乘上期望其实就是所有方案的不同配对数之和。

问题转化为在所有选物品的方案中个数的奇数的物品种类数 $\div 2$ 的和是多少。

注意到如果我们在第 $i$ 种物品上拿了 $j$ 个，且 $j$ 为奇数，那么方案数是和选其它物品的方式，是无关的，只需要保证其它物品加起来选了 $2n-j$ 的就行了，简单统计一下方案数，其实就是 $\sum_{j\in\text{odd}} \binom{k_i}{j}\binom{s-k_i}{2n-j}$（$\text{odd}$ 表奇数集合）。

显然对于每种物品直接暴力计算是 $O(nm)$ 的。

把 $k_i$ 相同的我们可以加在一起，记满足 $k_i=k$ 的有 $c_k$ 种物品，答案就是 $\sum_{j\in\text{odd}}\sum_k c_k\binom{k}{j}\binom{s-k}{2n-j}$。

是否直接拆开扔一个差卷积就做完了？

no，还有一处细节，就是我们不能直接单独算 $(s-k)!$ 和 $\frac{1}{(s-k-2n+j)!}$ 这个东西，因为这个 $s$ 可能去到 $nm$ 级别，就是 $10^{11}$ 那么大，不可能直接去算，而且还很难处理乘完 $998244353$ 后变成 $0$ 的问题。但是 $s-k$ 和这个 $s-k-2n+j$ 相差应该不会太大，在 $O(n)$ 范围内。

所以我们把这个东西转化为下降幂的形式，$\frac{(s-k)!}{(s-k-2n+j)!}=(s-k)^{\underline{2n-j}}=\frac{s^{\underline{2n-j+k}}}{s^{\underline{k}}}$。

但是我们在计算下降幂的时候仍然会出现会在取模意义下越过 $0$ 的情况（如计算 $998244354^{\underline{3}}\equiv 1 \times 0 \times 998244352$ 这种，乘起来会变成 $0$）。而且因为指数很小，所以最多跨越一次，于是我们分情况讨论：

1. $s^{\underline{2n-j+k}}$ 越过了 $0$，$s^{\underline{k}}$ 没越过 $0$，这种分子是 $998244353$ 的倍数，而分母不是的，最后贡献还是 $0$，不用考虑。

2. $s^{\underline{k}}$ 越过了 $0$，$s^{\underline{2n-j+k}}$ 没越过 $0$。因为 $2n-j+k>k$，所以这种情况不存在。

3. $s^{\underline{k}},s^{\underline{2n-j+k}}$ 都没越过 $0$，这种和原来一样算就行了。

4. $s^{\underline{k}},s^{\underline{2n-j+k}}$ 都越过了 $0$，这种跨越前的肯定都消掉了，跨越后的正常算就行了。

所以我们需要将 3，4 两种情况分别进行一次卷积，再相加起来。

### 代码

```cpp
#include<bits/stdc++.h>
#define ll long long
#define il inline
using namespace std;
const int sz=(1<<21);
int glim(int x){
	int res=1;
	while(res<x) res<<=1;
	return res;
}
const int mod=998244353;
const int inv2=(mod+1)/2;
const int inv3=(mod+1)/3;
il int mul(int x,int y){
	return (ll)x*y%mod;
}
il int add(int x,int y){
	return x+y<mod?x+y:x+y-mod;
}
il int sub(int x,int y){
	return x<y?x-y+mod:x-y; 
}
il int qpow(int x,int y=mod-2){
	int res=1;
	while(y){
		if(y&1) res=mul(res,x);
		y>>=1;x=mul(x,x);
	}
	return res;
}
int rev[sz+5],tmp1,tmp2,now,stp,invn;
void ntt(int *f,int n,bool r){
	for(int i=0;i<n;i++){
		rev[i]=rev[i>>1]>>1;
		if(i&1) rev[i]|=(n>>1);
	}
	for(int i=0;i<n;i++)
		if(i<rev[i]) swap(f[i],f[rev[i]]);
	for(int i=2;i<=n;i<<=1){
		stp=qpow(r?3:inv3,(mod-1)/i);
		for(int j=0;j<n;j+=i){
			now=1;
			for(int k=j;k<(j|(i>>1));k++){
				tmp1=f[k],tmp2=mul(f[k|(i>>1)],now);
				f[k]=add(tmp1,tmp2),f[k|(i>>1)]=sub(tmp1,tmp2); 
				now=mul(now,stp);
			}
		}
	}
	if(r==0){
		invn=qpow(n);
		for(int i=0;i<n;i++) f[i]=mul(f[i],invn);
	}
}
int n,m,k,lim,c[sz+5],F[sz+5],G[sz+5],ans;ll s;
int fac[sz+5],finv[sz+5],f[sz+5],lst,mx;
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++) scanf("%d",&k),s+=k,++c[k],mx=max(mx,k);
	fac[0]=1;
	for(int i=1;i<=sz;i++) fac[i]=mul(fac[i-1],i);
	finv[sz]=qpow(fac[sz]);
	for(int i=sz-1;~i;i--) finv[i]=mul(finv[i+1],i+1);
	f[0]=1,lst=4*n+1;
	for(int i=1,j=s%mod;i<=4*n;i++,j--){
		if(!j){lst=i-1;break;}
		f[i]=mul(f[i-1],j);
	}
	for(int i=1;i<=min(2*n,lst);i++) F[i]=mul(c[i],mul(fac[i],qpow(f[i])));
	for(int i=1;i<=mx;i+=2) G[mx-i]=mul(finv[i],finv[2*n-i]);
	lim=glim(min(2*n,lst)+mx);
	ntt(F,lim,1),ntt(G,lim,1);
	for(int i=0;i<lim;i++) F[i]=mul(F[i],G[i]);
	ntt(F,lim,0);
	for(int i=mx,j=0;i<min(2*n,lst)+mx;i++,j++) ans=add(ans,mul(F[i],mul(f[2*n+j],finv[j])));
	if(lst!=4*n+1){
		memset(F,0,sizeof F),memset(G,0,sizeof G);
		f[lst+1]=1;
		for(int i=lst+2,j=mod-1;i<=4*n;i++,j--) f[i]=mul(f[i-1],j);
		for(int i=lst+1;i<=2*n;i++) F[i]=mul(c[i],mul(fac[i],qpow(f[i])));
		for(int i=1;i<=mx;i+=2) G[mx-i]=mul(finv[i],finv[2*n-i]);
		lim=glim(2*n+mx);
		ntt(F,lim,1),ntt(G,lim,1);
		for(int i=0;i<lim;i++) F[i]=mul(F[i],G[i]);
		ntt(F,lim,0);
		for(int i=mx,j=0;i<2*n+mx;i++,j++) ans=add(ans,mul(F[i],mul(f[2*n+j],finv[j])));
	}
	printf("%d",mul(ans,inv2));
	return 0;
}
```
