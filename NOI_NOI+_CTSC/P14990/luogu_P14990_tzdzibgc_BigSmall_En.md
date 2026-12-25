介绍一种复杂度同样为 $O(2^{n+m})$ 但与官解不同的做法。

首先对不完美度有贡献的四元组所对应四个位置的颜色只能为如下两种情况

```
0 1  |  1 0
1 0  |  0 1
```

故我们将所选择的行列集合中所有位置涂上相同的颜色，包含这些集合位置的四元组不会对答案有贡献。因此我们只需要计算选择集合外的子图中的不美观度。为了方便，我们定义 $dp(S,T)$ 表示 $a,b\in S,c,d\in T$ 且不美观的四元组的总数（这里的 $S,T$ 是题面 $S,T$ 的补集），同时也有 $w(i)$ 表示 $dp(S,T)=i$ 的 $S,T$ 个数。

------

$S,T$ 可以用二进制数表示状态，记 $num(S)$ 表示 $S$ 中二进制位为 $1$ 的个数。

显然当 $num(S)<2$ 或 $num(T)<2$ 时，$dp(S,T)=0$。

否则假设 $i,j$ 为 $S$ 中不同且为 $1$ 的两个二进制位，则有
$$
dp(S,T)=dp(S-2^i,T)+dp(S-2^j,T)-dp(S-2^i-2^j,T)+g(i,j,T)
$$
其中 $g(i,j,T)$ 表示 $a=i,b=j,c,d\in T$ 且不美观的四元组的总数。

$i,j$ 的选取没有要求，可以预处理出每一个状态 $S$ 的最高和最低为 $1$ 的位置表示 $i,j$。

将 $S$ 从小到大枚举即可完成这个动态规划的过程。

------

现在考虑怎么预处理出 $g(i,j,T)$，类似的假设 $k,l$ 为 $T$ 中不同且为 $1$ 的两个二进制位，有
$$
g(i,j,T)=g(i,j,T-2^k)+g(i,j,T-2^l)-g(i,j,T-2^k-2^l)+v(i,j,k,l)
$$
其中 $v(i,j,k,l)$ 表示四元组 $(i,j,k,l)$ 是否不美观，不美观为 $1$，否则为 $0$。

这一步需要枚举 $i,j$ 再从小到达枚举 $T$ 计算，实际上完整的复杂度为 $O(2^{n+m}+n^22^m)$。

具体代码如下，代码的变量定义与题解略有不同。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
typedef unsigned long long ull;
const int N=13;

int n,m,k;
int s[N][N],val[N][N][N][N],f[N][N][1<<N],dp[1<<N][1<<N];
int num[1<<N],lef[1<<N],rit[1<<N];

ull bot[N*N*N*N];

int main(){
	for(int i=1;i<(1<<12);++i){
		int cnt=0;lef[i]=12,rit[i]=0;
		for(int j=0;j<12;++j){
			if((i>>j)&1){
				++cnt;
				lef[i]=min(lef[i],j);
				rit[i]=max(rit[i],j);
			}
		}
		num[i]=cnt;
	}
	int Test=3;
	scanf("%d",&Test);
	while(Test--){
		scanf("%d%d%d",&n,&m,&k);
		for(int i=0;i<n;++i)
			for(int j=0;j<m;++j)
				scanf("%d",&s[i][j]);
		// n=12,m=12,k=100;
		// for(int i=1;i<=n;++i){
		// 	for(int j=1;j<=m;++j)
		// 		s[i][j]=rand()%2;
		// }
		for(int i=0;i<=n*m*n*m;++i){
			bot[i]=0;
		}
		for(int a=0;a<n;++a){
			for(int b=a+1;b<n;++b){
				for(int c=0;c<m;++c){
					for(int d=c+1;d<m;++d){
						if(s[a][c]==s[b][d]&&s[b][c]==s[a][d]&&s[a][c]!=s[a][d])
							val[a][b][c][d]=1;
						else val[a][b][c][d]=0;
					}
				}
			}
		}
		for(int a=0;a<n;++a){
			for(int b=a+1;b<n;++b){
				f[a][b][0]=0;
				for(int T=1;T<(1<<m);++T){
					if(num[T]<2)continue;
					int l=(1<<lef[T]),r=(1<<rit[T]);
					f[a][b][T]=f[a][b][T^l]+f[a][b][T^r]-f[a][b][T^l^r]+val[a][b][lef[T]][rit[T]];
				}
			}
		}
		for(int T=0;T<(1<<m);++T){
			if(num[T]<2){
				bot[0]+=(1<<n);
				continue;
			}
			for(int S=0;S<(1<<n);++S){
				if(num[S]<2){
					++bot[0];continue;
				}
				int l=1<<lef[S],r=1<<rit[S];
				dp[T][S]=dp[T][S^l]+dp[T][S^r]-dp[T][S^l^r]+f[lef[S]][rit[S]][T];
				++bot[dp[T][S]];
			}
		}
		ull ans=0;
		for(int i=0;i<=n*m*n*m;++i){
			if(bot[i]==0)continue;
			ull x=bot[i],y=1;
			for(int j=1;j<=k;++j)y=y*x;
			ans=ans+y;
		}
		printf("%llu\n",ans);
	}
	return 0;
}
```
