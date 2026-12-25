~~居然能交题解，水一发~~。

首先注意到这道题本质上等价于对于一个图求生成树数量，根据 [矩阵树定理](https://oi-wiki.org/graph/matrix-tree/#cayley-%E5%85%AC%E5%BC%8F)，我们把这个图的度数矩阵 $D$ 和邻接矩阵 $L$ 分别算出来，然后令 $L' = L - D$，则有原图生成树个数等于 $\det(L')$，然后使用高斯消元加辗转相除计算行列式即可，复杂度 $\mathcal{O}(n^3\log{v})$。

坑点：首先注意这题要求取模，所以要用辗转相除，不能直接消元，以及给点编号时跳过柱子，最后不要漏了四面皆柱的孤点。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
constexpr const ll mod=1e9,N=12,M=12;
ll a[N*M][M*N],b[N*M][M*N],cnt;
int n,m,fx[]={0,1,0},fy[]={0,0,1},idx[N][N];
inline ll id(ll x,ll y){if(idx[x][y])return idx[x][y];return idx[x][y]=++cnt;}
char s[15][15];
ll det(int n,int m,ll a[][N*M]){
    ll an=1;
    for(int i=1;i<=n;i++){
    	for(int j=i+1;j<=n;j++){
    		while(a[j][i]){
    			if(!a[i][i]){
    				swap(a[i],a[j]);
    				an=(mod-an)%mod;
				}
				ll q=a[i][i]/a[j][i];
				for(int k=i;k<=m;k++){
					ll x=a[i][k],y=a[j][k],z=((i128)x-(i128)q*y)%mod;
					if(z<0)z+=mod;
					a[i][k]=y;
					a[j][k]=z;
				}
				an=(mod-an)%mod;
			}
		}
        if(!a[i][i])return 0;
        an=(i128)an*a[i][i]%mod;
    }
    return an;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++)scanf("%s",s[i]+1);
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)if(s[i][j]=='.')id(i,j);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int k=1;k<=2;k++){
				int tx=i+fx[k],ty=j+fy[k];
				if(s[i][j]=='.'&&s[tx][ty]=='.'){
					a[id(tx,ty)][id(tx,ty)]++;
					a[id(i,j)][id(i,j)]++;
					b[id(tx,ty)][id(i,j)]=b[id(i,j)][id(tx,ty)]=1;
				}
			}
		}
	}
	for(int i=1;i<cnt;i++)for(int j=1;j<cnt;j++)a[i][j]=(a[i][j]-b[i][j]+mod)%mod;
	if(cnt>1)printf("%lld",det(cnt-1,cnt-1,a));
	else puts("0");
}
```
