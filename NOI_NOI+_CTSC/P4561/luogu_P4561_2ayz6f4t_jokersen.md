不难发现一个长度为 $n$ 的数列，设 $p$ 为有序数列数，用 Gobo sort 的期望轮数为 $\dfrac{n!}{p}$。

记 $b_x=\sum_{i=1}^n [a_i=x]$，设 $k=\max_{i=1}^n a_i$。

有序数列数为 $\prod_{i=1}^k b_i!$。

要求期望轮数最多，即要让 $\prod_{i=1}^k b_i!$ 最小。

由阶乘的增长速度越来越快可知尽量平均 $b$ 是最优的。

于是在 $[l,r]$ 中填 $m$ 个数就变为选 $m$ 个 $x\in [l,r]$ 将 $b_x\gets b_x+1$， 要让 $b$ 尽量平均。

可以先将 $b_{l\sim r}$ 排序，从小往大填，每次给前缀加 $1$，每一个 $b_i$ 加到 $b_{i+1}$ 为止，这样可以保证最平均。

但值域很大无法求出 $b$ 数组，记录 $c_x=\sum_{i=l}^r [b_i=x]$，这样就不用排序，前缀加变为给 $c$ 单点修改。

给 $c$ 修改的具体过程：

若当前要给 $b_i$ 做前缀加到 $b_i+1$，由上述过程可以看出 $\forall j<i,b_j=b_i$，因此相当于 $c_{b_i+1}\gets c_{b_i},c_{b_i}\gets 0$，消耗 $c_{b_i}$ 个数。

当剩余要填的数 $t<c_{b_i}$ 时，$c_{b_i+1}\gets t,c_{b_i}\gets c_{b_i}-t$。

这个过程是 $\mathcal O(\dfrac{m}{n})$ 的。

注意填完之后将 $i\notin [l,r]$ 的 $b_i$ 统计到 $c$ 中。

$$
\prod_{i=1}^k b_i!\\
=\prod_{i=0}^\infty i!^{\sum_{j=1}^k [b_j=i]}\\
=\prod_{i=0}^\infty i!^{c_i}
$$

答案可以 $\mathcal O(\dfrac{m}{n}\log V)$ 求出。

但当 $m$ 较大 $n$ 较小时，计算 $c$ 和统计答案时时间复杂度不对。

此时可以特判：

若处理到了 $c_{n}$，则后面的 $c$ 此时都是 $0$。设剩余要填的数为 $t$，最终结果就是

$$
c_{n+\lceil\frac{t}{c_n}\rceil}=t\bmod c_n\\
c_{n+\lfloor\frac{t}{c_n}\rfloor}=c_n-(t\bmod c_n)
$$

设 $p=n+\lfloor\frac{t}{c_n}\rfloor$，则答案为 $p!^{c_p}(p+1)!^{c_{p+1}}$，可以预处理 $0\sim m$ 的阶乘 $\mathcal O(\log V)$ 算出。

```cpp
#include<bits/stdc++.h>
#define x first
#define v second
#define N 200005
#define M 10000005
using namespace std;
const int P=998244353;
int n,m,l,r,c[N],f[N+M];
int qpow(int x,int y){
	int res=1;while(y){
		if(y&1) res=1ll*res*x%P;
		x=1ll*x*x%P,y>>=1;
	}return res;
}
int main(){
	int T;scanf("%d",&T);
	f[0]=1;for(int i=1;i<N+M;i++) f[i]=1ll*f[i-1]*i%P;
	while(T--){
		unordered_map<int,int>a;
		scanf("%d%d%d%d",&n,&m,&l,&r);
		int tot=f[n+m],ans=1;c[0]=r-l+1,a.clear();
		for(int i=1,x;i<=n;i++) c[i]=0,scanf("%d",&x),a[x]++;
		for(auto p:a) if(p.x>=l&&p.x<=r) c[p.v]++,c[0]--;
		for(int i=0;m&&i<n;i++)
			if(m>=c[i]) c[i+1]+=c[i],m-=c[i],c[i]=0;
			else c[i+1]+=m,c[i]-=m,m=0;
		if(m){
			int t=m%c[n],p=n+m/c[n];
			ans=1ll*ans*qpow(f[p],c[n]-t)%P;
			ans=1ll*ans*qpow(f[p+1],t)%P,c[n]=0;
		}for(auto p:a) if(p.x<l||p.x>r) c[p.v]++;
		for(int i=0;i<=n;i++) ans=1ll*ans*qpow(f[i],c[i])%P;
		printf("%lld\n",1ll*tot*qpow(ans,P-2)%P);
	}
	return 0;
}
```
