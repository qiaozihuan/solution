首先，我们观察到一共只有 $4$ 种原材料，容易想到状压，记录当前已经采购的材料有哪几种于是我们非常自然地得到了这样一个状态：$f_{st,i,j}$ 表示当前采购的原材料为 $st$，位于 $i$ 路口，花了 $j$ 时间的方案数，那么答案就是 $\sum_{i=0}^{T}f_{15,1,i} $。

看一看时间复杂度，wow，居然到达了惊人的 $w=2$，$O(w^4nT)$，而且空间也绝对完蛋。

考虑进一步优化，我们把 $st$ 从状态里面去掉，用容斥来进行计算（看起来好像没什么用，但是对后续优化有帮助），我们用 $f_{i,j}$ 表示位于 $i$ 路口，花了 $j$ 时间的方案数，在做容斥时分别计算不取某个或某些原材料的方案数，那么答案就是：$\sum_{st=0}^{15} (-1)^{cnt_{st}}\sum_{i=0}^{T}f_{1,i} $。

于是我们发现，好像没什么用，空间时间照样超时，怎么办呢？首先这个状态肯定是不能要了，我们观察数据范围发现这个 $n$ 很小，而且状态只从 $j-1$ 和 $j-2$ 转移过来，是不是和斐波那契数列的求解很像？于是我们可以用矩阵乘法来解决这个问题（如果前面没有容斥，这里就不能用矩阵乘法优化了）。

构造矩阵，我们可以用 $1$ 到 $n$ 表示当前的答案，$n+1$ 到 $n+n$ 表示上一步的答案，再用 $0$ 表示所有答案的和。然后对于可以经过商店的边 $u \to v$，$bas_{u+n,v}=1$，对于所有边，$bas_{u,v}=1$（详细构造方式看代码）。

这样空间就开的下了，$w=2$，时间复杂度为 $O(w^4n^3 \log T)$。

代码如下：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=55,M=505,mod=5557;
int n,m,t,u[M],v[M],w[M],ans;
struct mat{
	int a[N][N];
	mat(){
		memset(a,0,sizeof a);
		return;
	}
	mat operator*(const mat &b)const{
		mat res;
		for(int i=0;i<=n*2;i++){
			for(int j=0;j<=n*2;j++){
				for(int k=0;k<=n*2;k++){
					res.a[i][j]=(res.a[i][j]+a[i][k]*b.a[k][j]%mod)%mod;
				}
			}
		}
		return res;
	}
};
int fp(mat a,int b){
	mat res;
	res.a[0][1]=1;
	while(b){
		if(b&1)res=res*a;
		a=a*a;
		b>>=1;
	}
	return (res.a[0][1]+res.a[0][0])%mod;
}
void dfs(int p,int st,int cnt){
	if(p>=4){
		mat bas,res;
		for(int i=1;i<=m;i++){
			if((st&w[i])==0)bas.a[u[i]+n][v[i]]=1;
			bas.a[u[i]][v[i]]=1;
		}
		for(int i=1;i<=n;i++){
			bas.a[i][i+n]=1;
		}
		bas.a[0][0]=bas.a[1][0]=1;
		res.a[0][1]=1;
		int now=fp(bas,t);
		if(cnt%2==0)ans=(ans+now)%mod;
		else ans=(ans-now+mod)%mod;
		return;
	}
	dfs(p+1,st,cnt);
	dfs(p+1,st|(1<<p),cnt+1);
	return;
}
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=m;i++){
		char s[6];
		int len;
		scanf("%lld%lld%s",&u[i],&v[i],s);
		len=strlen(s);
		for(int j=0;j<len;j++){
			if(s[j]=='B')w[i]|=1<<0;
			if(s[j]=='J')w[i]|=1<<1;
			if(s[j]=='M')w[i]|=1<<2;
			if(s[j]=='P')w[i]|=1<<3;
		}
	}
	scanf("%lld",&t);
	dfs(0,0,0);
	printf("%lld",ans);
	return 0;
}
```
