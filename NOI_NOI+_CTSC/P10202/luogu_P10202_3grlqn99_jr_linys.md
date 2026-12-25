[P10202 [湖北省选模拟 2024] 沉玉谷 / jade](https://www.luogu.com.cn/problem/P10202)

首先每次操作后玉石的编号不更新得到的结果与更新的结果是双射的。

定义 $g_{i,j,k}$ 为区间 $[i,j]$ 的玉石用 $k$ 步消掉，且最后一步为 $(i,j)$ 的答案。  
定义 $f_{i,j,B,k}$ 为区间 $[i,j]$ 的玉石中有颜色为 $B$ 的玉石没有消掉（$B=0$ 则全消），操作步数为 $k$ 的答案。

$g_{i,j,k}$ 的转移：  
枚举区间 $[x,y](i<x,y<j)$，使得 $[i,x-1],[y+1,j]$ 的玉石颜色都为 $B$，那么累加上 $f_{x,y,B,k-1}$。

$f_{i,j,0,k}$ 的转移：  
1. $f_{i,j,0,k}$ 包含了 $g_{i,j,k}$。
2. 枚举断点 $x$，把 $f_{i,x,0,l}$ 和 $g_{x+1,j,k-l}$ 乘起来，由于两者的操作顺序可以调换，乘上 $C(k,l)$。

$f_{i,j,B,k}(B\neq 0)$ 的转移：
1. 枚举断点 $x$，把 $f_{i,x,B,l}$ 和 $g_{x+1,j,k-l}$ 乘起来，乘上 $C(k,l)$。
2. 枚举区间 $[x,y](i<x,y<j)$，使得 $[x,y]$ 的玉石颜色都为 $B$，把 $f_{i,x-1,B,l}$ 和 $g_{y+1,j,k-l}$ 乘起来，乘上 $C(k,l)$。

时间按复杂度 $O(n^6)$，空间复杂度 $O(n^4)$。  
精细实现可以做到 $O(n^5)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
template<typename T=int> T read(){
	char c;bool f=1;
	while(!isdigit(c=getchar())) if(c=='-') f=0;
	T x=c^'0';
	while(isdigit(c=getchar())) x=x*10+(c^'0');
	return f?x:-x;
}
template<class T>void Min(T &a,T b){if(b<a) a=b;}
template<class T>void Max(T &a,T b){if(b>a) a=b;}
const int N=50;
int n,a[N+5],b[N+5][N+5];
const ll mod=1000000007;
ll g[N+2][N+2][N+2],f[N+2][N+2][N+2][N+2],C[N+5][N+5];
template<class T> void Mo(T &x){
	while(x>=mod) x-=mod;
}
template<class T> T mo(T x){
	while(x>=mod) x-=mod;
	return x;
}

int main(){
	n=read();
	for(int i=1;i<=n;++i) a[i]=read();
	C[0][0]=1;
	for(int i=1;i<=n;++i){
		b[i][i]=a[i];
		for(int j=i+1;a[j]==a[j-1];++j) b[i][j]=a[i];
		C[i][0]=1;
		for(int j=1;j<=i;++j) C[i][j]=mo(C[i-1][j-1]+C[i-1][j]);
		f[i][i][0][1]=g[i][i][1]=1;
	}
	for(int len=2;len<=n;++len){
		for(int i=1,j=len;j<=n;++i,++j){
			auto G=g[i][j];auto F=f[i][j];
			if(b[i][j]) Mo(G[1]+=1);
			for(int x=i+1;x<j&&b[i][x-1];++x){
				int B=a[i];
				for(int y=j-1;y>=x&&B==b[y+1][j];--y){
					auto F=f[x][y];
					for(int k=1;k<=y-x+1;++k) Mo(G[k+1]+=mo(F[0][k]+F[B][k]));
				}
			}
			for(int k=1;k<=len;++k) Mo(F[0][k]+=G[k]);
			for(int x=i;x<j;++x){
				for(int k=1;k<=x-i+1;++k)
					for(int l=1;l<=j-x;++l){
						F[0][k+l]=(F[0][k+l]+f[i][x][0][k]*g[x+1][j][l]%mod*C[k+l][k])%mod;
						for(int y=1;y<=n;++y) F[y][k+l]=(F[y][k+l]+f[i][x][y][k]*g[x+1][j][l]%mod*C[k+l][k])%mod;
					}
			}
			for(int x=i+1;x<j;++x){
				int B=a[x];
				for(int y=x;y<j&&b[x][y];++y)
					for(int k=1;k<=x-i;++k)
						for(int l=1;l<=j-y;++l)
							F[B][k+l]=(F[B][k+l]+(f[i][x-1][0][k]+f[i][x-1][B][k])*g[y+1][j][l]%mod*C[k+l][k])%mod;
			}
		}
	}
	ll ans=0;
	for(int i=1;i<=n;++i) Mo(ans+=f[1][n][0][i]);
	printf("%lld",ans);
}
```
