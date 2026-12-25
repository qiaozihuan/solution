令 $n=N,k=\lvert U\rvert$，本题中 $k=4$。

考虑 DP，设 $f_{i,x,S}$ 表示第 $i$ 秒走到了第 $x$ 个点，已经取到的集合为 $S$ 的方案数，答案即为 $\sum_{i=0}^{T} f_{i,1,U}$。

显然可以将 $f_{i-1,x,S},f_{i,x,S},\sum_{j=0}^{i}f_{j,1,U}$ 之间的转移写成矩阵乘法的形式，时间复杂度 $O(n^38^k\log T)$，无法通过。

考虑容斥，设最终取到的集合与 $S'$ 无交的方案数为 $F(S')$，则答案为 $\sum_{S'}(-1)^{\lvert S'\rvert}F(S')$。

此时 DP 就不需要记录已经取到的集合了，可以设 $f_{i,x}$ 表示第 $i$ 秒走到了第 $x$ 个点且已经取到的集合与 $S'$ 无交的方案数，同样使用矩阵乘法，时间复杂度 $O(n^3\log T)$。

总时间复杂度 $O(2^kn^3\log T)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
const int mod=5557;
const int N=30;
const int S=(1<<4)+5;
int rd_(){
	int res=0;
	char c=getchar();
	while(!(c=='B'||c=='J'||c=='M'||c=='P'))c=getchar();
	while(c=='B'||c=='J'||c=='M'||c=='P'){
		if(c=='B')res|=1;
		if(c=='J')res|=2;
		if(c=='M')res|=4;
		if(c=='P')res|=8;
		c=getchar();
	}
	return res;
}
struct E{
	int v,w;
};
int n,m,T,msk,pct[S];
vector<E>g[N];
struct matr{
	int n,m,a[N*2][N*2];
	void clr(){
		for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)a[i][j]=0;
	}
};
matr operator * (const matr &a,const matr &b){
	matr c;
	c.n=a.n,c.m=b.m;
	c.clr();
	for(int i=1;i<=a.n;i++)for(int k=1;k<=b.m;k++)for(int j=1;j<=a.m;j++)
	c.a[i][k]=(c.a[i][k]+a.a[i][j]*b.a[j][k]%mod)%mod;
	return c;
}
matr operator ^ (matr a,int b){
	matr r=a;
	b--;
	while(b){
		if(b&1)r=r*a;
		a=a*a;
		b>>=1;
	}
	return r;
}
matr ff,ss;
int F(int st){
	ff.n=ff.m=n*2+1;
	ff.clr();
	ff.a[n*2+1][n*2+1]++;
	for(int u=1;u<=n;u++){
		ff.a[n+u][u]++;
		for(auto e:g[u]){
			ff.a[n+u][n+e.v]++;if(n+e.v==n+1)ff.a[n+u][n*2+1]++;
			if(!(e.w&st)){
				ff.a[u][n+e.v]++;
				if(n+e.v==n+1)ff.a[u][n*2+1]++;
			}
		}
	}
	ss.n=1,ss.m=n*2+1;
	ss.clr();
	ss.a[1][n+1]++;
	ss.a[1][n*2+1]++;
	ff=ff^T;
	ss=ss*ff;
	return ss.a[1][n*2+1];
}
void main(){
	msk=(1<<4)-1;
	scanf("%d %d",&n,&m);
	for(int i=1,u,v,w;i<=m;i++){
		scanf("%d %d",&u,&v);
		w=rd_();
		g[u].push_back({v,w});
	}
	scanf("%d",&T);
	for(int i=0;i<=msk;i++)pct[i]=pct[i>>1]+(i&1);
	int ans=0;
	for(int i=0;i<=msk;i++){
		if(pct[i]%2==0)ans=(ans+F(i))%mod;
		else ans=(ans-F(i)+mod)%mod;
	}
	printf("%d\n",ans);
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```
