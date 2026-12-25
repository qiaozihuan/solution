## 题目分析

容易想到设节点 $i$ 的电势为 $u_i$，建立方程组求解。

首先读入 $k$ 个电势，并构造 $k$ 个方程。对于电势 $u_i$，对应的方程中 $u_i$ 的系数为 $1$，等号右边为 $u_i$。

其次读入 $m$ 个定值电阻。对于 $u,v$ 之间的定值电阻 $r$，更新邻接矩阵中 $i,j$ 之间的边权。边权初始为无穷大，每次更新时，若原边权为 $r_0$，由电阻并联公式知新边权为 $\frac{r_0r}{r_0+r}$。

接下来构造剩余 $n-k$ 个方程。对于不在 $k$ 个节点中的节点 $i$，由基尔霍夫定律知 $\sum_{j\ne i}\frac{u_i-u_j}{r_{i,j}}=0$，则方程中 $u_i$ 的系数为 $\sum_{j\ne i}\frac1{r_{i,j}}$，$u_j$ 的系数为 $-\frac1{r_{i,j}}$，等号右边为 $0$。

最后使用高斯消元法求解，依次回答询问即可。

## AC 代码

```
#include<algorithm>
#include<iomanip>
#include<iostream>
using namespace std;
const int N=204;
int n,m,k,q,p[N];
bool f[N];
double r[N][N],a[N][N],s[N];
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>k>>q;
	while(k--){
		int i,u;
		cin>>i>>u;
		a[i][i]=f[i]=1;
		a[i][n+1]=u;
	}
	while(m--){
		int i,j;
		double r1;
		cin>>i>>j>>r1;
		if(r[i][j])r1=(r1*r[i][j])/(r1+r[i][j]);
		r[j][i]=r[i][j]=r1;
	}
	for(int i=1;i<=n;i++){
		if(f[i])continue;
		for(int j=0;j<=n;j++){
			if(!r[i][j])continue;
			double inv=1./r[i][j];
			a[i][i]+=inv;
			a[i][j]-=inv;
		}
	}
	for(int i=1;i<=n;i++)p[i]=i;
	for(int i=1;i<=n;i++){
		int j=i;
		while(!a[p[j]][i])j++;
		swap(p[i],p[j]);
		for(j=i+1;j<=n;j++){
			double t=a[p[j]][i]/a[p[i]][i];
			for(k=i+1;k<=n+1;k++)a[p[j]][k]-=t*a[p[i]][k];
		}
	}
	for(int i=n;i;i--){
		double t=a[p[i]][n+1];
		for(int j=i+1;j<=n;j++)t-=s[j]*a[p[i]][j];
		s[i]=t/a[p[i]][i];
	}
	while(q--){
		int i,j;
		cin>>i>>j;
		cout<<fixed<<setprecision(2)<<s[i]-s[j]<<'\n';
	}
}
```
