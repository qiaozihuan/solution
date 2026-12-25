显然加成牌尽可能多用到 $k-1$ 一定最优。\
对加成（$a$ 数组），攻击（$b$ 数组）先降序排序，考虑 dp：\
设 $f(i,j,0/1)$ 表示前 $i$ 个加成选 $j$ 个的最大化乘积之和，显然有：

- $j\le k-1$

此时所有牌都需要用。\
$f(i,j,0)=f(i-1,j,0)+f(i-1,j,1)$\
$f(i,j,1)=(f(i-1,j-1,0)+f(i-1,j-1,1))a_i$
- $j> k-1$

此时只有前 $k-1$ 大才有用，也就是说选当前牌只是增加方案数。\
$f(i,j,0)=f(i-1,j,0)+f(i-1,j,1)$\
$f(i,j,1)=f(i-1,j-1,0)+f(i-1,j-1,1)$

设 $g(i,j,0/1)$ 表示前 $i$ 个攻击选 $j$ 个和之和，显然有：

$g(i,j,0)=g(i-1,j,0)+g(i-1,j,1)$

$g(i,j,1)=g(i-1,j-1,1)+g(i-1,j-1,0)+\binom{i-1}{j-1}b_i$

- 枚举选了 $i\in[0,k-1]$ 张加成牌。

钦定选择了第 $j$ 张加成牌，共有 $\sum\limits_{j=i}^{n}f(j,i,1)$ 的倍率之和。
钦定选择了第 $j$ 张攻击牌，$\sum_{j=k-i}\limits^{n} g(j,k-i,1) \binom{n-j}{m-k}$。\
$m−k$ 张不用的只能从排在它后面的 $n−x$ 张更小的牌里选。

这部分答案直接相乘即可。
- 枚举选了 $i\in[k,m]$ 张加成牌。

枚举第 $k-1$ 大的强化牌在原数组中的位置 $j$。前 $k-1$ 张牌产生的乘积和为 $f(j,k-1,1)$。剩下的 $i - (k-1)$ 张强化牌无法打出，只能从排在 $j$ 后面的 $n-x$ 张更小的牌里随便选。\
$\sum\limits_{j=k-1}^n f(j,k-1,1)\binom{n-j}{i - k + 1}$。\
只打一张最大的，其他只占方案数。\
$\sum\limits_{j=1}^n b_j \binom{n-j}{m-i-1}$。
这部分答案也是直接相乘即可。

Notice：
- $k=1$。
- $m$ 会到 $3000$。
- 出 $0$ 张加成牌的倍率之和为方案数而不是 $0$。
- $f(i,0,0)=1$。
- 别忘排序。

Code：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3050,M=6e4,p=998244353;
int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=res*x%p;
		x=x*x%p,y/=2;
	}
	return res;
}
int fac[M],inv[M];
int C(int n,int m){
	if(n<0||m<0||n<m)return 0;
	return fac[n]*inv[m]%p*inv[n-m]%p;
}
int t,n,m,k;
int a[N],b[N],f[N][N][2],g[N][N][2];
void sol(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	sort(a+1,a+1+n,greater<int>());
	sort(b+1,b+1+n,greater<int>());
	for(int i=0;i<=n;i++){
		for(int j=0;j<=m;j++){
			f[i][j][0]=f[i][j][1]=g[i][j][0]=g[i][j][1]=0;
		}
	}
	f[0][0][0]=1;
	for(int i=1;i<=n;i++){
		f[i][0][0]=1;
		for(int j=1;j<=k-1;j++){
			f[i][j][0]=(f[i-1][j][0]+f[i-1][j][1])%p;
			f[i][j][1]=(f[i-1][j-1][0]+f[i-1][j-1][1])%p*a[i]%p;
		}
		for(int j=k;j<=m;j++){
			f[i][j][0]=(f[i-1][j][0]+f[i-1][j][1])%p;
			f[i][j][1]=(f[i-1][j-1][0]+f[i-1][j-1][1])%p;
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			g[i][j][0]=(g[i-1][j][0]+g[i-1][j][1])%p;
			g[i][j][1]=(g[i-1][j-1][1]+g[i-1][j-1][0]+C(i-1,j-1)*b[i]%p)%p;
		}
	}
	int ans=0;
	for(int i=0;i<=k-1;i++){
		int res1=0,res2=0;
		if(i==0)res1=1;
		for(int j=i;j<=n;j++){
			res1=(res1+f[j][i][1])%p;
		}
		for(int j=k-i;j<=n;j++){
			res2=(res2+g[j][k-i][1]*C(n-j,m-k)%p)%p;
		}
		ans=(ans+res1*res2%p)%p;
	}
	for(int i=k;i<=m;i++){
		int res1=0,res2=0;
		if(k==1)res1=C(n,i);
		for(int j=k-1;j<=n;j++){
			res1=(res1+f[j][k-1][1]*C(n-j,i-k+1)%p)%p;
		}
		for(int j=1;j<=n;j++){
			res2=(res2+b[j]*C(n-j,m-i-1)%p)%p;
		}
		ans=(ans+res1*res2%p)%p;
	}
	cout<<ans<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	fac[0]=1;
	for(int i=1;i<M;i++){
		fac[i]=fac[i-1]*i%p;
	}
	inv[M-1]=qpow(fac[M-1],p-2);
	for(int i=M-2;i>=0;i--){
		inv[i]=(i+1)*inv[i+1]%p;
	}
	cin>>t;
	while(t--)sol();
}
```
