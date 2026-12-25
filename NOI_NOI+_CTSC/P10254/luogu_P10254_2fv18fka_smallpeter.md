直接计算所有情况下 $\sum_{i=1}^n i\times a_i$ 并不是很好计算，我们考虑将其转化一下。

- 结论 ：$\sum_{i=1}^n i\times a_i=\sum_{i=1}^ni^2+\sum_{x<y\land a_x>ay} a_y-a_x$

- 证明 ：假设对于 1 到 $i-1$ 此结论成立。设 $a_x=i$ ，依次交换 $(x,x+1),(x+1,x+2)\dots(i-1,i)$，则权值增加了 $\sum_{j=x+1}^{i}{a_j}-a_x$，故成立。

首先考虑计算出逆序对数为 $k$ 的排列数，设 $f_{i,j}$ 表示只考虑前 $i$ 个数的相对位置，已经确定前 $i-1$ 个数的相对位置，且逆序对数为 $j$ 的方案数。枚举 $i$ 在前 $i-1$ 个数中插入的位置，则可以得到
$$

f_{i,j}=\sum_{k=0}^{i-1} f_{i-1,j-k}
$$

用前缀和优化可以做到 $O(n^3)$。

现在把答案拆成 $f_{n,k}\times \sum_{i=1}^n i^2 +\sum_{x<y\land a_x>ay} a_y-\sum_{x<y\land a_x>ay} a_x$，考虑分别计算 $\sum_{x<y\land a_x>ay} a_y$ 与 $\sum_{x<y\land a_x>ay} a_x$。设 $g_{i,j}$ 表示只考虑前 $i$ 个数的相对位置，已经确定前 $i-1$ 个数的相对位置，且逆序对数为 $j$ 的权值总和。同样是枚举 $i$ 在前 $i-1$ 个数中插入的位置，则可以得到 

$$
g_{i,j}=\sum_{k=0}^{i-1} g_{i-1,j-k}+i\times k\times f_{i-1,j-k}
$$


这个式子我们不能利用前缀和快速计算，于是我们考虑继续改写式子。 

$$
g_{i,j}=\sum_{k=0}^{i-1} g_{i-1,j-k}+i\times (j-(j-k))\times f_{i-1,j-k}
$$

$$
g_{i,j}=\sum_{k=0}^{i-1} g_{i-1,j-k}+i\times j\times \sum_{k=0}^{i-1}f_{i-1,j-k}-i\times \sum_{k=0}^{i-1}(j-k)\times f_{i-1,j-k}
$$

这个形式就好看多了，可以直接上前缀和优化了。

求另一部分也同理，就不再赘述。

总复杂度 $O(n^3)$，需要滚动数组来优化空间。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define LL long long
#define LD long double
#define fi first
#define se second
#define pb push_back
#define pii pair<LL,LL>
#define mem(a,x) memset((a),(x),sizeof(a))

//#define long long int
#define LLL __int128

template<typename type>
inline void read(type &x)
{
	x=0;bool flag(0);char ch=getchar();
	while(!isdigit(ch)) flag=ch=='-',ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	flag?x=-x:0;
}

template<typename type>
inline void write(type x,bool mode=1)//0为空格，1为换行
{
	x<0?x=-x,putchar('-'):0;static short Stack[50],top(0);
	do Stack[++top]=x%10,x/=10; while(x);
	while(top) putchar(Stack[top--]|48);
	mode?putchar('\n'):putchar(' ');
}

LL qsm(LL a,LL b,LL mod){
	LL ans=1,sum=a;
	while(b){
		if(b&1) ans=ans*sum%mod;
		sum=sum*sum%mod;
		b>>=1;
	}
	return ans;
}

const LL N=3e2+10,M=5e4+10,mod=998244353;

LL n,k,f[2][M],g1[2][M],g2[2][M],sum[2][M][4];

LL calc(LL i,LL l,LL r,LL op){
	return (sum[i][r][op]-(l>0?sum[i][l-1][op]:0)+mod)%mod;
}

void solve(){
	read(n),read(k);
	f[0][0]=1;
	LL op=1;
	for(LL i=1;i<=n;i++,op^=1){
		sum[op^1][0][0]=f[op^1][0];
		for(LL j=1;j<=k;j++) sum[op^1][j][0]=(sum[op^1][j-1][0]+f[op^1][j])%mod;
		for(LL j=1;j<=k;j++) sum[op^1][j][1]=(sum[op^1][j-1][1]+f[op^1][j]*j%mod)%mod;
		sum[op^1][0][2]=g1[op^1][0];
		for(LL j=1;j<=k;j++) sum[op^1][j][2]=(sum[op^1][j-1][2]+g1[op^1][j])%mod;
		sum[op^1][0][3]=g2[op^1][0];
		for(LL j=1;j<=k;j++) sum[op^1][j][3]=(sum[op^1][j-1][3]+g2[op^1][j])%mod;
		for(LL j=0;j<=k;j++){
			f[op][j]=calc(op^1,max((LL)0,j-i+1),j,0);
			g1[op][j]=(calc(op^1,max((LL)0,j-i+1),j,2)+i*j%mod*calc(op^1,max((LL)0,j-i+1),j,0)%mod-i*calc(op^1,max((LL)0,j-i+1),j,1)%mod+mod)%mod;
			g2[op][j]=(calc(op^1,max((LL)0,j-i+1),j,3)+(n-i+1)*j%mod*calc(op^1,max((LL)0,j-i+1),j,0)%mod-(n-i+1)*calc(op^1,max((LL)0,j-i+1),j,1)%mod+mod)%mod;
		}
	}
	LL sum=n*(n+1)*(2*n+1)/6;
	LL ans=sum*f[n&1][k]%mod;
	ans=(ans-g1[n&1][k]+g2[n&1][k]+mod)%mod;
	write(ans);
}

int main(){
	LL T=1;
//	read(T);
	while(T--){
		solve();
	}
}
```
