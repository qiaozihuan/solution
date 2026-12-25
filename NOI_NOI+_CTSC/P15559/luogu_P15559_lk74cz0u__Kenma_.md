鞅！的！停！时！定！理！

首先将 $m$ 乘 $2$。

考虑构造势能函数 $f(x)$ 表示大小为 $x$ 的集合的势能，那么初势能为 $\sum_{i=1}^n f(a_i)$，末势能为 $f(m)$，不妨设末势能 $f(m)=0$，那么我们要求的答案就是 $\sum_{i=1}^n f(a_i)$。

考虑解出 $f$ 每一项的值，以 $f(k)$ 为例，可以用一个方程描述它。具体来说，首先枚举 $k$ 集合向外匹配的对数 $j$，然后再枚举这 $j$ 对中选择加入集合的对数 $k$，那么大小为 $k$ 的集合变成了大小为 $i-j+2k$ 的集合，这种情况发生的概率就是关于 $k$ 的方程中，$i-j+2k$ 项的系数。

具体来说，这个系数为：

$$\binom{i}{j}\binom{m-i}{j}(i-j-1)!!(m-i-j-1)!!j!\binom{j}{k}\dfrac{1}{(m-1)!!}\dfrac{1}{2^j}$$

解释一下，大概就是先选出 $j$ 对和集合外配对的元素，然后自由排列这 $j$ 对并将剩下对自由匹配，然后从 $j$ 对中点出来 $k$ 对选到集合内。

我们可以 $O(m^2)$ 求出一个方程的所有系数，那么最后我们高斯消元即可求出答案。

复杂度为 $O(m^3+n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=998244353,maxn=400;
int binpow(int a,int b){
	if(!b) return 1;
	int res=binpow(a,b/2);
	if(b&1) return res*res%mod*a%mod;
	else return res*res%mod;
}
int T,n,m,x,a[405][405],C[405][405],fac[405],pw[405],fac2[405],ans[405];
void guass(){
	for(int i=1;i<=m;i++){
		int div=a[i][i],inv=binpow(div,mod-2);
		for(int j=i;j<=m+1;j++) a[i][j]=a[i][j]*inv%mod;
		for(int j=i+1;j<=m;j++){
			div=a[j][i];
			for(int k=i;k<=m+1;k++) a[j][k]=(a[j][k]-div*a[i][k])%mod;
		}
	}
	ans[m]=a[m][m+1];
	for(int i=m-1;i>=1;i--){
		ans[i]=a[i][m+1];
		for(int j=i+1;j<=m;j++) ans[i]=(ans[i]-a[i][j]*ans[j])%mod;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	fac[0]=1;
	for(int i=1;i<=maxn;i++) fac[i]=fac[i-1]*i%mod;
	fac2[0]=fac2[1]=1;
	for(int i=2;i<=maxn;i++) fac2[i]=fac2[i-2]*(i-1)%mod;
	C[0][0]=1;
	for(int i=1;i<=maxn;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=(C[i-1][j-1]+C[i-1][j])%mod;
	}
	pw[0]=1;
	for(int i=1;i<=maxn;i++) pw[i]=pw[i-1]*(mod/2+1)%mod;
	cin>>T;
	while(T--){
		cin>>n>>m;
		m<<=1;
		int invm=binpow(fac2[m],mod-2);
		for(int i=1;i<m;i++){
			a[i][i]=1;
			for(int j=(i&1);j<=i && j<=m-i;j+=2) for(int k=0;k<=j;k++) if(i+k*2-j>0) a[i][i+k*2-j]=(a[i][i+k*2-j]-C[i][j]*C[m-i][j]%mod*fac2[i-j]%mod*fac2[m-i-j]%mod*fac[j]%mod*C[j][k]%mod*invm%mod*pw[j])%mod;
			a[i][m+1]=i*binpow(m,mod-2)%mod;
		}
		a[m][m]=1;
		guass();
		int sum=0;
		for(int i=1;i<=n;i++) cin>>x,sum=(sum+ans[x])%mod;
		sum=(sum+mod)%mod;
		cout<<sum<<'\n';
		for(int i=0;i<=m+1;i++) for(int j=0;j<=m+1;j++) a[i][j]=ans[i]=0;
	}
	return 0;
}
```
