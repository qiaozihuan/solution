提供一个能做更强问题的做法，可以把本题的两条路径扩展为多条，如果扩展为 $l$ 条则时间复杂度为 $O((l+k)^3)$。

先考虑这个题怎么做，首先题目等价于选出两条不相交路径，要求每个关键点都被至少一条路径经过。

我们定义 $k+2$ 组起点和终点，对于第 $i$ 组：

- 若 $i=1$，则起点为 $(1,2)$，终点为 $(n-1,m)$；
- 若 $i=2$，则起点为 $(2,1)$，终点为 $(n,m-1)$；
- 否则，起点和终点均为第 $i-2$ 个关键点。

我们定义 $\text{ways}(i,j)$ 为第 $i$ 组中的起点随意向右、下走走到第 $j$ 组中的终点的方案数，容易使用组合数算出。当然，对于不合法的情况，方案数就是 $0$。

构造 $k+2$ 阶方阵 $A$，对于下标 $i,j$：

- 如果 $i>2$ 并且 $i=j$，$A_{i,j}=0$。
- 否则如果 $i>2$，$A_{i,j}=-\text{ways}(i,j)$。
- 否则，$A_{i,j}=\text{ways}(i,j)$。

我们声称 $\det(A)$ 即为答案，接下来考虑这为什么是对的：

考虑组合意义：相当于给每个起点选择下一步要走到的位置。如果一个关键点没有被经过，其必然是选择了自己，会被我们设置的 $A_{i,i}=0$ 击杀掉。

此时这两条路径中的每一条都形如，从 $(1,2)$ 或 $(2,1)$ 开始，走到若干个关键点上，最终到达 $(n-1,m)$ 或 $(n,m-1)$。一条路径在排列上形如一个置换环，或者两条路径相交的时候，总共形成一个大置换环。而我们所设置的 $A_{i,j}=-\text{ways}(i,j)$ 提供了路径长度减一次的 $-1$ 贡献，正好能够消除后面 $k$ 个点对排列符号的影响。

所以这样就做到三次方了，显然可以扩展到 DAG 上做多条路径的问题。

但是这样过不了本题，考虑怎么使用这个做法通过本题。

先把关键点按 $x$ 为第一关键字，$y$ 为第二关键字排序，此时容易发现对于 $A$ 右下角的 $k\times k$ 子矩阵，只有对角线上方有值，对角线以及对角线下方都是 $0$。

那么只需要把最左边两列拿出来放到最后两列的位置即可，这样就是上海森堡矩阵了，直接高斯消元的时间复杂度就是平方的。

最后由于本题的题意，要考虑两条不交路径哪条先走，方案数要乘个 $2$，就做完了，再加上预处理组合数，时间复杂度 $\Theta(n+m+k^2)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2e6+10,mod=1e9+7;
int n,m,k,fac[N],invfac[N],sx[N],sy[N],tx[N],ty[N],a[2010][2010],res=1;
pair<int,int>p[N];
inline int qpow(int a,int b){int res=1;while(b){if(b&1)res=res*a%mod;a=a*a%mod;b>>=1;}return res;}
inline int C(int n,int m){
	if(m>n||m<0)return 0;
	return fac[n]*invfac[m]%mod*invfac[n-m]%mod;
}
inline int get(int x,int y,int xx,int yy){return C(xx+yy-x-y,xx-x);}
inline void work(){
	for(int i=1;i<=k+2;i++){
		int u=i;
		while(u<=k+2&&!a[u][i])u++;
		if(u>k+2)return;
		if(u!=i)swap(a[i],a[u]),(res*=(mod-1))%=mod;
		int iv=qpow(a[i][i],mod-2);
		for(int j=i+1;j<=k+2;j++){
			const int t=a[j][i]*iv%mod;
			if(!t)continue;
			for(int d=i;d<=k+2;d++)(a[j][d]-=a[i][d]*t)%=mod;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	fac[0]=1;
	for(int i=1;i<N;i++)fac[i]=fac[i-1]*i%mod;
	invfac[N-1]=qpow(fac[N-1],mod-2);
	for(int i=N-2;~i;i--)invfac[i]=invfac[i+1]*(i+1)%mod;
	cin>>n>>m>>k,sx[1]=1,sy[1]=2,sx[2]=2,sy[2]=1,tx[1]=n-1,ty[1]=m,tx[2]=n,ty[2]=m-1;
	int kk=0;
	for(int i=1,x,y;i<=k;i++){
		cin>>x>>y;
		if((x==1&&y==1)||(x==n&&y==m))continue;
		kk++,p[kk].first=x,p[kk].second=y;
	}
	k=kk;
	sort(p+1,p+1+k);
	for(int i=1;i<=k;i++)sx[i+2]=tx[i+2]=p[i].first,sy[i+2]=ty[i+2]=p[i].second;
	for(int i=1;i<=k+2;i++)for(int j=1;j<=k+2;j++){
		a[i][j]=get(sx[i],sy[i],tx[j],ty[j]);
		if(j>2)(a[i][j]*=(mod-1))%=mod;
	}
	for(int i=3;i<=k+2;i++)a[i][i]=0;
	for(int i=1;i<=k;i++)for(int j=1;j<=k+2;j++)swap(a[j][i+1],a[j][i+2]),swap(a[j][i],a[j][i+1]);
	work();
	for(int i=1;i<=k+2;i++)(res*=a[i][i])%=mod;
	res=(res%mod+mod)%mod*2%mod;
	return cout<<res,0;
}
```
