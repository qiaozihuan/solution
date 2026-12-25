>君にそう言って欲しかっただけなの
>
>_多希望听你 如此向我倾诉_
>
>その声に包まれていたかったの
>
>_渴望着 被这音律紧紧包覆_


如果确定了一个方案，那么每个人的取值范围是一段区间，而且要求这些区间互相不交，但是有一种特殊情况是两个区间的交为 $1$，且编号较大的在下面。

继续观察，可以发现一个人最后的区间一定是包含这个人的和的，那么可以确定这些人的顺序了，设排序之后第 $i$ 个人的真实成绩为 $s_i$。那么可以考虑一个 DP。设 $f_{i,j}$ 为第 $i$ 个人的上端点为 $j$ 的最少代价。容易发现 $j$ 这一维只能取到 $[\sum_{i\leq j}s_j,s_{i+1}+\sum_{i\leq j}s_j]$，所以有用的状态数是 $O(mk)$ 的。

考虑转移。对每个人预处理出来一个背包 $g_{i,j}$ 表示有没有一种方案选了 $i$ 个分数公开，公开的分数总和为 $j$。然后据此处理出 $mn_{i,j}$ 表示满足 $k\geq j$ 且 $g_{i,k}=1$ 的最小的 $k$。假如能处理出来这个 $mn_{i,j}$，那么就能 $O(m)$ 转移 $f$ 的一个状态。

考虑如何预处理出背包。直接朴素背包是 $O(m^3k)$ 的，可以 bitset 优化除一个 $w$，但是对每个人做一遍肯定不行。考虑优化。注意到对于一个 $i$ 我们只需要 $[\sum_{i\leq j}s_j,s_{i+1}+\sum_{i\leq j}s_j]$ 之中的背包状态，但是处理这些不能避免处理底下那些状态，因为要从他们转移过来。真的不行吗？我们一开始让背包全选，然后依次考虑每个物品让他不选即可。

这样背包的总复杂度降为 $O(m^3k)$。对于 $mn$ 可以直接处理。于是就解决了这个题。

但是一个更为简洁的写法是，设 $f_{i,j}$ 表示前 $i$ 个人，公开 $j$ 个分数的最小上端点值。这样也能做并且码量很小。

```cpp
#include <bits/stdc++.h>
using namespace std;
//#define int long long
typedef pair<int,int> pii;
#define fi first
#define se second
#define mp make_pair
#define pb push_back
const int N=2e4+10,M=110,K=110,INF=0x3f3f3f3f,mod=1e9+7;
char st;
int n,m,k,a[N][M],s[N],mx;
int f[N][M*K];
namespace bf{
	int o[N],mn[M][M*K];
	bool g[2][M][M*K];
	int p;
	void calc(int c,int l){
		for(int i=0;i<=m;i++){
			for(int j=s[c];j>=l;j--){
				g[0][i][j]=g[1][i][j]=0;
			}
		}
		p=0;
		g[p][m][s[c]]=1;
		for(int i=1;i<=m;i++){
			p^=1;
			for(int j=0;j<=m;j++){
				for(int k=l;k<=s[c];k++){
					g[p][j][k]=g[p^1][j][k];
					if(j<m&&k+a[c][i]<=s[c])
						g[p][j][k]|=g[p^1][j+1][k+a[c][i]];
				}
			}
		}
		for(int j=0;j<=m;j++){
			mn[j][s[c]+1]=INF;
			for(int k=s[c];k>=l;k--){
				mn[j][k]=mn[j][k+1];
				if(g[p][j][k])mn[j][k]=k;
			}
		}
	}
	inline bool get(int x,int y){return g[p][x][y];}
	inline int getL(int x,int y){return y;}
	inline int getR(int x,int y){return (m-x)*k+y;}
	void solve(){
		for(int i=1;i<=n;i++)o[i]=i;
		sort(o+1,o+1+n,[&](int x,int y){return s[x]==s[y]?x>y:s[x]<s[y];});
		o[0]=n+1;
		o[n+1]=n+2;
		s[n+2]=m*k+1;
		for(int i=0;i<=n;i++)
			for(int j=s[o[i]];j<=s[o[i+1]];j++)
				f[i][j]=INF;
		f[0][0]=0;
		for(int i=1;i<=n;i++){
			calc(o[i],s[o[i-1]]);
			for(int j=s[o[i-1]];j<=s[o[i]];j++){
				if(f[i-1][j]==INF)continue;
				for(int c=0;c<=m;c++){
					int x=mn[c][j+1];
					if(x!=INF){
						int l=getL(c,x),r=getR(c,x);
						if(!(l==j&&o[i-1]<o[i]))
							if(!(l<j||r>s[o[i+1]]))
							f[i][r]=min(f[i][r],f[i-1][j]+c);
					}
					x=j;
					if(get(c,x)){
						int l=getL(c,x),r=getR(c,x);
						if(!(l==j&&o[i-1]<o[i]))
							if(!(l<j||r>s[o[i+1]]))
								f[i][r]=min(f[i][r],f[i-1][j]+c);
					}
				}
			}
		}
		int ans=INF;
		for(int x=s[o[n]];x<=m*k;x++)ans=min(ans,f[n][x]);
		cout<<ans<<endl;
	}
}
signed main(){
//	freopen("comp.in","r",stdin);
//	freopen("comp.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
			cin>>a[i][j],s[i]+=a[i][j],mx=max(mx,a[i][j]);
	bf::solve();
	return 0;
}
```
