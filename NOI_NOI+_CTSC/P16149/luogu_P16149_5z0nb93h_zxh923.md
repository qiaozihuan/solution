### 思路

我们宣称对于任意大小为 $n$ 的完全图 $K_n$，总存在一个点连接的所有边的颜色相同。

证明考虑归纳法，当 $n\le 3$ 时结论显然成立。

考虑对于完全图 $K_n$，我们删掉其一个点 $u$，那么对于更小一级的完全图，会存在一个点 $v$ 连出的同色菊花，不妨设这种颜色为 $c_1$。

那么若 $u,v$ 之间的边的颜色是 $c_1$，则 $v$ 仍然是一个合法点。否则我们设 $u,v$ 之间的边的颜色是 $c_2$，且有 $c_2\ne c_1$。

那么对于任意不同于 $u,v$ 的点 $w$，考虑 $u,v,w$ 构成的三元环，显然 $v,w$ 之间边的颜色是 $c_1$，$v,u$ 之间边的颜色是 $c_2$，所以 $u,w$ 之间边的颜色只能在 $c_1$ 和 $c_2$ 中取。

若对于所有的 $w$，我们都让 $u,w$ 之间边的颜色是 $c_2$，则 $u$ 是一个合法点。所以 $u$ 连出的边里必须只有 $c_1,c_2$ 两种颜色，同时不能有一种没有。

我们找到一个与 $u$ 之间边颜色为 $c_1$ 的 $w$。对于不同于 $u,v,w$ 的任意点 $a$，考虑四元环 $v\rightarrow u\rightarrow w\rightarrow a\rightarrow v$。可以发现这四条边的颜色分别为 $c_2,c_1,c_3,c_1$，其中 $c_3$ 不知道是什么颜色。不难发现 $c_3$ 只能是 $c_1$，否则这个四元环就爆了。

于是对于任意 $w$ 连出去的边，颜色都为 $c_1$，所以 $w$ 是合法点。

综上，根据归纳法，我们总能找到一个点连出的所有边颜色相同。

同时，我并不认为每次找一条与上一条颜色不同的边一直走下去直到走出来回路的这个证明是正确的，因为你无法保证第一条边和最后一条边的任何关系。

考虑有了这个结论之后怎么做。

就是我们每次删掉当前完全图中的那个发出星射线的点，然后令这个点的颜色为其连接的边的颜色。然后把所有点按照其被删除的时间戳排序，按照这个顺序进行 dp。

可以发现一个合法的选点的集合一定满足，除了时间戳最大的点，剩下所有的点颜色都相同。

设 $f_i$ 表示答案为 $i$ 的 $S$ 个数。然后随着每次加入一个点，你就宣称这个点这一次必须要选，然后因为你遍历的顺序所以这个点是目前时间戳最大的点，所以剩下的点颜色必须全都相同。显然你枚举颜色之后方案数就是组合数了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
// #define ll __int128
// #define ull unsigned int
#define N 305
#define M 200005
#define K 20
// #define B 13331
#define mod 1000000007
#define pii pair<int,int>
#define x first
#define y second
#define pct __builtin_popcount
#define mpi make_pair
#define pi acos(-1)
#define inf 2e18
#define poly vector<int>
using namespace std;
int Tc=1,n,a[N][N],c[N][N],buc[N],f[N],tot[N];
bool st[N];
void solve(int cs){
    if(!cs)return;
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cin>>a[i][j];
		}
	}
	for(int i=0;i<=n;i++){
		for(int j=0;j<=i;j++){
			if(!j)c[i][j]=1;
			else c[i][j]=(c[i-1][j-1]+c[i-1][j])%mod;
		}
	}
	int cnt=0;
	while(cnt<n){
		int i=1;
		for(;i<=n;i++){
			if(st[i])continue;
			bool flag=1;
			int col=-1;
			for(int j=1;j<=n;j++){
				if(i==j||st[j])continue;
				if(col!=-1&&a[i][j]!=col){
					flag=0;
					break;
				}
				col=a[i][j];
			}
			if(!flag)continue;
			buc[++cnt]=max(col,0ll);
			st[i]=1;
		}
	}
	int res=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			f[j]=0;
		}
		f[1]=1;
		for(int j=0;j<=300;j++){
			for(int k=i;k;k--){
				int tmp=f[k];
				f[k]=0;
				for(int l=k;l<=tot[j];l++){
					(f[l+1]+=tmp*c[tot[j]][l])%=mod;
				}
				for(int l=0;l<min(tot[j]+1,k);l++){
					(f[k]+=tmp*c[tot[j]][l])%=mod;
				}
			}
		}
		for(int j=1;j<=i;j++){
			(res+=f[j]*j)%=mod;
		}
		tot[buc[i]]++;
	}
	cout<<res<<'\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // cin>>Tc;
    // init();
    for(int cs=1;cs<=Tc;cs++){
        solve(cs);
    }
    // cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
    // cerr<<(&st-&ed)/1048576.0<<'\n';
    return 0;
}
```
