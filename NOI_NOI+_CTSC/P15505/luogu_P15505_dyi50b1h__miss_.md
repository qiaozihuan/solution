先将环复制一遍，只考虑不超过 $n$ 的区间。

>关键观察：发生交叉前，从第一条边的终点到交叉边的起点，必须沿圆周单向前进。因此 dp 无后效性。
>

设 $fl[l][r]$：只使用 $[l,r]
$ 中的港口，从 $l$ 出发的不相交路径的最大边数。

$fr[l][r]$：只使用 $[l,r]$ 中的港口，从 $r$ 出发的不相交路径的最大边数。

转移考虑从 $l$ 出发，若第一步走到 $t$，后面只能走到 $[l+1,t]$ 和 $[t,r]$；从 r 出发同理。有：

$$fl[l][r]=\max_{l<t\le r}(fl[l][r],1+\max(fr[l+1][t],fl[t][r])$$

$$fr[l][r]=\max_{l\le t<r}(fr[l][r],1+\max(fr[l][t],fl[t][r-1])$$

显然 $k=0$ 的答案为 
$\max_{1\le i\le n}\{fl[i][i+n-1]\}$。

### 处理唯一一次相交
设 $(a,b)$ 为第一条边，$(x,y)$ 为交叉边，由于圆周有顺时针和逆时针两个展开方向，钦定$b<y<a<x<b+n$，则整条路径为 $a\to b\ \rightsquigarrow\ x\to y\ \rightsquigarrow\text{终点}$。
> 关键观察：从 $b+n$ 到 $x$ 这段路径编号严格递减。

原因在于：

1. 在走到交叉边之前，路径不能越过第一条边，因此这些点都在 $a$ 与 $b+n$ 之间。
2. 为了不与边 $x\to y$ 相交，这些点又必须全部位于 $[x,b+n]$。
3. 一条不相交路径从区间最右端走到最左端时，每走一步，后续都必须留在当前边靠近终点的一侧，因此编号严格递减。

设 $g[l][r]$：从 $r$ 到 $l$，编号严格递减路径的最大边数。转移很自然：$g[l][r]=\max_{l\le t<r}(g[l][r],1+g[l][t])$。

经过交叉边 $(x.y)$ 后，只能选择
“$[b+1,y]$，从右端点 $y$ 出发 ”和“$[y,a-1]$，从左端点 $y$ 出发”两段区间。因此，固定$(a,b),(x,y)$ 的答案为 $2+g[x][b+n]+\max(fr[b+1][y],fl[y][a-1])$。

现在要枚举四个点，是 $\mathcal O(n^4)$ 的，考虑优化。

不妨固定 $b,y$，从大到小枚举 $a$。

每次 $a$ 减一，只增加一个新的候选点 $x=a+1$，所以可以 $\mathcal O(1)$ 转移。
$$
best=\max_{\substack{a<x<b+n\\x\to y}}g[x][b+n].
$$
若存在 $(a,b)$，就用
$$
2+best+\max\bigl(fr[b+1][y],fl[y][a-1]\bigr)
$$
更新答案，并记录起点 $a$。

反转圆周展开顺序后再做一次 dp，就覆盖了另一种交叉方向。

总时间复杂度 $\mathcal O(n^3)$。代码好写。
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1010,INF=1e9; 
int n,m,K,ans,s=1,id[N];
bool e[N][N],a[N][N];
int fl[N][N],fr[N][N],g[N][N];
void solve(int op){
	for(int i=1;i<=m;++i){
		int x=(i-1)%n+1;
		id[i]=op?n-x+1:x;
	}
	for(int i=1;i<=m;++i)
		for(int j=1;j<=m;++j) a[i][j]=e[id[i]][id[j]];
	for(int i=1;i<=m;++i) fl[i][i]=fr[i][i]=g[i][i]=0;
	for(int len=2;len<=n;++len){
		for(int l=1;l+len-1<=m;++l){
			int r=l+len-1;
			int L=0,R=0,res=-INF;
			for(int t=l+1;t<=r;++t){
				if(a[l][t]) L=max(L,1+max(fr[l+1][t],fl[t][r]));
			}
			for(int t=l;t<r;++t){
				if(!a[r][t]) continue;
				R=max(R,1+max(fr[l][t],fl[t][r-1]));
				if(g[l][t]>=0) res=max(res,1+g[l][t]);
			}
			fl[l][r]=L,fr[l][r]=R;
			g[l][r]=res;
		}
	}
	for(int i=1;i<=n;++i){
		if(fl[i][i+n-1]>ans){
			ans=fl[i][i+n-1];
			s=id[i];
		}
	}
	if(!K) return ;
	for(int b=1;b<=n;++b){
		int r=b+n;
		for(int y=b+1;y<=r-3;++y){
			int res=-INF;
			for(int i=r-2;i>y;--i){
				int x=i+1;
				if(a[x][y] && g[x][r]>=0) res=max(res,g[x][r]);
				if(res<0 || !a[i][b]) continue;
				if(2+res+max(fr[b+1][y],fl[y][i-1])>ans){
					ans=2+res+max(fr[b+1][y],fl[y][i-1]);
					s=id[i];
				}
			}
		}
	}
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
	cin>>n>>K;
	for(int i=1,x;i<=n;++i){
		while(cin>>x){
			if(x==0) break;
			e[i][x]=1;
		}
	}
	m=2*n;
	solve(0);
	if(K) solve(1);
	cout<<ans<<"\n"<<s; 
	return 0;
}
```
