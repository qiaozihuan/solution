公平组合游戏，考虑构造 SG 函数。

显然可以枚举所有的子状态，然后递归下去。对于一个子状态 $[u,d,l,r]$，表示 $u\le x\le d$，$l\le y\le r$ 的这个矩形，并且显然可以记忆化。

考虑可以切割的地方，一行里面的 `h` 是等价的，一列里面的 `v` 是等价的，所以可以合并处理。至于判断这里面有没有 `#`，可以通过前缀和查询。

所以对于每一层的判断就可以做到 $O(n+m)$，状态数量是 $O(n^2m^2)$，然后由于 $n$ 和 $m$ 是同级的，相当于 $O(n^5)$，空间是 $O(n^4)$，足以通过这道题目。

应该没有什么别的细节了，SG 函数的构造还是比较简单的，只要透彻理解即可。如果不会，建议从 Nim 游戏学起，一定要理解原理。

具体地，对于这一题，每一个子状态的所有可能组合的 $\operatorname{mex}$ 其实就是两个子状态的 SG 函数异或值，我们把所有的异或值记录下来取 $\operatorname{mex}$ 就是这一层的异或值。而记录下来的 $0$ 的数量就是第一步先手可以操作的方式数量。

其他的没有什么了，自认为实现的还算不错。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int maxn = 16;

struct node{
	int sg=-1;
	int ways=0;
	
};

struct Game{
	int row[maxn][maxn],col[maxn][maxn];
	node f[maxn][maxn][maxn][maxn];

	node dfs(int u,int d,int l,int r){
		if(u>d || l>r) return {0,0};
		node &res=f[u][d][l][r];
		if(res.sg!=-1) return res;

		int cnt[2*maxn];
		memset(cnt,0,sizeof(cnt));
		for(int i=u;i<=d;i++){
			if(row[i][r]!=row[i][l-1]) continue;
			int g=dfs(u,i-1,l,r).sg ^ dfs(i+1,d,l,r).sg;
			cnt[g]+=r-l+1;
		}
		for(int j=l;j<=r;j++){
			if(col[d][j]!=col[u-1][j]) continue;
			int g=dfs(u,d,l,j-1).sg ^ dfs(u,d,j+1,r).sg;
			cnt[g]+=d-u+1;
		}

		int sg=0;
		while(cnt[sg]) ++sg;
		res={sg,cnt[0]};
		return res;
	}

	Game(){
		memset(row,0,sizeof(row));
		memset(col,0,sizeof(col));
	}
};

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

	int T;
	cin>>T;
	for(int t=1;t<=T;t++){
		int n,m;
		cin>>n>>m;
		Game game;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				char c; cin>>c;
				game.row[i][j] = game.row[i][j-1]+(c=='#');
				game.col[i][j] = game.col[i-1][j]+(c=='#');
			}
		}
		cout<<"Case #"<<t<<": "<<game.dfs(1,n,1,m).ways<<"\n";
	}

	return 0;
}
```

本文使用 ChatGPT 辅助检查错别字并规范 Markdown、LaTeX 排版。
