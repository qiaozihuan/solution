# 分析
首先我们发现这是一个完全图，容易发现蓝色和红色的边是一条双向边的正反两个方向，于是我们考虑只考虑一种颜色的答案。

我们可以发现走边的颜色，也就是方向是只有在 $1$，或者是 $2$ 的地方改变，所以我们考虑记录左右端点的颜色，类似连续段 dp 地做。

我们定义 $f_{i,j,k,l}$ 表示有 $i$ 个左端点为 $0$，右端点为 $0$ 的连续段，有 $j$ 个左端点为 $0$，右端点为 $1$ 的连续段，有 $k$ 个左端点为 $1$，右端点为 $0$ 的连续段，有 $l$ 个左端点为 $1$，右端点为 $1$ 的连续段。转移要讨论不加进来，加入左边，加入右边，合并连续段，自成连续段这几种情况。最后统计答案时可以分讨发现不能有左端点为 $1$，右端点为 $1$ 的情况，然后左端点为 $0$，右端点为 $0$ 的情况的边没有定向，所以答案为 $\sum_{a,b,c} f_{a,b,c,0} \times 2^a \times (a+b+c)!$。时间复杂度 $O(n^5)$。

底下注释有大致的转移流程。
# 代码
```cpp
#include <cstdio>
#include <algorithm>
#include <cstring>
#define p 1000000007
#define N 51
using namespace std;
int n,f[N][N][N][N],g[N][N][N][N],pw[N],fac[N],ans;
char s[N];
inline int mod(int x){
	if(x>=p) return x-p;
	return x;
}
int main(){
	scanf("%d %s",&n,s+1);
	fac[0]=pw[0]=1;
	for(int i=1;i<=n;i++){
		pw[i]=mod(pw[i-1]<<1);
		fac[i]=1ll*fac[i-1]*i%p;
	} 
	f[0][0][0][0]=1;
	for(int i=3;i<=n;i++){
		for(int j=0;j<i-2;j++) for(int k=0;k+j<i-2;k++) for(int l=0;l+j+k<i-2;l++) for(int o=0;o+j+k+l<i-2;o++){
			g[j][k][l][o]=f[j][k][l][o];
			f[j][k][l][o]=0;
		} 
		for(int j=0;j<i-2;j++) for(int k=0;k+j<i-2;k++) for(int l=0;l+j+k<i-2;l++) for(int o=0;o+j+k+l<i-2;o++) if(g[j][k][l][o]){
			f[j][k][l][o]=mod(f[j][k][l][o]+g[j][k][l][o]);
			if(s[i]=='W'){
				if(k){
					f[j+1][k-1][l][o]=(f[j+1][k-1][l][o]+1ll*g[j][k][l][o]*k)%p;
					f[j][k][l][o]=(f[j][k][l][o]+1ll*k*g[j][k][l][o])%p;
				} 
				if(o) f[j][k][l+1][o-1]=(f[j][k][l+1][o-1]+1ll*g[j][k][l][o]*o)%p;
				if(j) f[j][k][l][o]=(f[j][k][l][o]+1ll*j*g[j][k][l][o])%p;
				f[j+1][k][l][o]=mod(f[j+1][k][l][o]+g[j][k][l][o]);
				if(j&&o) f[j-1][k][l+1][o-1]=(f[j-1][k][l+1][o-1]+1ll*g[j][k][l][o]*o%p*j)%p;
				if(o&&k) f[j][k-1][l][o]=(f[j][k-1][l][o]+1ll*g[j][k][l][o]*o%p*k)%p;
				if(j&&k) f[j][k-1][l][o]=(f[j][k-1][l][o]+1ll*g[j][k][l][o]*j%p*k)%p;
				if(k>=2) f[j][k-1][l][o]=(f[j][k-1][l][o]+1ll*k*g[j][k][l][o]%p*(k-1))%p;
			}
			else{
				if(j) f[j-1][k+1][l][o]=(f[j-1][k+1][l][o]+1ll*g[j][k][l][o]*j)%p;
				if(l){
					f[j][k][l][o]=(f[j][k][l][o]+1ll*g[j][k][l][o]*l)%p;
					f[j][k][l-1][o+1]=(f[j][k][l-1][o+1]+1ll*g[j][k][l][o]*l)%p;
				}
				if(o) f[j][k][l][o]=(f[j][k][l][o]+1ll*g[j][k][l][o]*o)%p; 
				f[j][k][l][o+1]=mod(f[j][k][l][o+1]+g[j][k][l][o]);
				if(j&&o) f[j-1][k+1][l][o-1]=(f[j-1][k+1][l][o-1]+1ll*g[j][k][l][o]*j%p*o)%p;
				if(j&&l) f[j][k][l-1][o]=(f[j][k][l-1][o]+1ll*g[j][k][l][o]*j%p*l)%p;
				if(l&&o) f[j][k][l-1][o]=(f[j][k][l-1][o]+1ll*g[j][k][l][o]*l%p*o)%p;
				if(l>=2) f[j][k][l-1][o]=(f[j][k][l-1][o]+1ll*g[j][k][l][o]*l%p*(l-1))%p;
			}
		}//分类讨论
	}
	for(int i=0;i<=n;i++) for(int j=0;i+j<=n;j++) for(int k=0;i+j+k<=n;k++) ans=(ans+1ll*pw[i]*f[i][j][k][0]%p*fac[i+j+k])%p;//统计答案
	printf("%d",ans);
	return 0;
}
//01->01 11->01 01->00 11->00
//0->00 0->01 01->0 11->0
//00->11 00->10 10->10 10->11
//1->10 10->1 1->11 00->1
```
