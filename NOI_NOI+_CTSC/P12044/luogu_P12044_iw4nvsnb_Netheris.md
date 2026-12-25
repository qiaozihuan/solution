题意：给定 $n$ 个大小为 $3n-3$ 的 01 向量，满足线性无关，现在要求选出若干个，满足它们的异或值 $\in [n,2n-2]$。


考虑“线性无关”这个条件有什么用：本质上就是将原向量放入线性基后，线性基大小也为 $n$。

然后考虑对于线性基的基底进行一下高斯消元，这样每一个基底都会有一个只存在于它的一个“题目”。

所以这样操作后，一个串的最大 $\text{popcount}$ 就变为了 $3n-3-(n-1)=2n-2$，也就是题目要求的上界。

接着考虑下界如何处理。显然的，如果当前已经存在一个串的 $\text{popcount}\ge n$，那么就有解。

如果 $\text{popcount}<n$，由于有线性无关的存在，下界是可以满足的，也就是将线性基的一个前缀异或起来。并且由于这时 $\text{popcount}<n$，所以异或一次最多增加 $n-1$ 的 $\text{popcount}$，所以上界也是合法的。

这样就做完了，用 `bitset` 维护线性基即可做到 $O(\frac{n^3}{w})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1005;
int n,m;
bitset<3005>a[Maxn],f[3005];
bitset<1005>g[3005];
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	n=read();m=3*n-3;
	for(int i=1;i<=n;i++){
		for(int j=1,x;j<=m;j++)scanf("%1d",&x),a[i][j]=x;
		bitset<1005>now;
		now.set(i);
		for(int j=1;j<=m;j++)if(a[i][j]==1){
			if(f[j][j]==1)now=now^g[j],a[i]=a[i]^f[j];
			else{f[j]=a[i];g[j]=now;break;}
		}
	}
	
	for(int j=1;j<=m;j++)if(f[j][j]==1)
		for(int i=1;i<j;i++)if(f[i][i]==1&&f[i][j]==1)f[i]=f[i]^f[j],g[i]=g[i]^g[j];
	
	for(int j=1;j<=m;j++)if(f[j].count()>=n){
		assert(f[j].count()<=2*n-2);
		int tot=0;
		for(int i=1;i<=n;i++)tot+=(g[j][i]==1);
		printf("%d\n",tot);
		for(int i=1;i<=n;i++)if(g[j][i]==1)printf("%d ",i);
		puts("");exit(0);
	}
	for(int j=1;j<=m;j++)if(f[j][j]==1){
		f[0]=f[0]^f[j];
		g[0]=g[0]^g[j];
		if(f[0].count()>=n){
			assert(f[0].count()<=2*n-2);
			int tot=0;
			for(int i=1;i<=n;i++)tot+=(g[0][i]==1);
			printf("%d\n",tot);
			for(int i=1;i<=n;i++)if(g[0][i]==1)printf("%d ",i);
			puts("");exit(0);
		}
	}
	puts("-1");
	return 0;
}

```
