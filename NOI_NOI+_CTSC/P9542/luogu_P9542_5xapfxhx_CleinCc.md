让我们从简单的特殊情况出发，比如图是一个环。

那这个时候每一步每个棋子移动的方向都是自由的。

如果这是个奇环，那容易发现任意节点都可以在任意位置聚在一起，因此答案就是 $cnt_0 \times cnt_1 \times maxw$，$maxw$ 为边权最大的边。

如果这是个偶环，我们对环奇偶染色，那容易发现奇偶性相同的任意节点都可以在奇偶性相同的任意位置聚在一起，因此答案就是 $(cnt_{0,0} \times cnt_{1,1} + cnt_{0,1} \times cnt_{1,0}) \times maxw$。

你发现有环的情况都能这么做，直接二分图染色判断有没有奇环就行了。

那没环呢？也就是一棵树的情况。

然后你发现如果有四个点 $a,b,c,d$，且存在 $(a,b)$，$(a,c)$，$(a,d)$ 边，那我任意操作 $b$ 的子树内的点都会使得一对在 $c,d$ 子树内的点的距离减少。进一步归纳，你会发现......这和偶环的情况还是一样：奇偶性相同的点都缩到一起了！继续用上面的做法就好。

那就只剩下一条链的情况了。

结果你发现它其实才是这题唯一的难点（

考虑合法的棋局长什么样：

- 排序后序列上相邻的棋子如果距离为偶数，可以直接并起来。

- 排序后序列上相邻的棋子距离不增。

考虑暴力 dp，设 $f_{i,l,r}$ 表示处理到链上第 $i$ 个位置，且序列上 $[l,r]$ 位置的棋子被并在这里的最大目数和。转移的话枚举下一段 $[r+1,r']$ 在第 $j$ 个位置，由于存在限制 $j-i \le x_{r+1}-x_r$，所以 $i,j,r'$ 的级别是 $O(n^2)$ 的，因此这个 dp 的复杂度是 $O(n^4)$，常数极小。

可以进一步优化到更优复杂度，但我摆了。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
using namespace std;
const int N=105;
const int M=10005;
const int inf=1000000005;
inline void chkmax(int &x,int y){ x=max(x,y); }
int n,m,K,x[N],c[N],deg[N],ru[M],rv[M],rw[M];
namespace subtask1{
	int flag,maxw,col[N],cnt[2][2]; vector<int>e[N];
	inline void getcol(int u){
		for(int v:e[u]){
			if(col[u]==col[v]) flag=0;
			else if(col[v]==-1) col[v]=col[u]^1,getcol(v);
		}
	}
	inline void solve(){
		for(int i=1;i<=m;i++){
			chkmax(maxw,rw[i]);
			e[ru[i]].emplace_back(rv[i]);
			e[rv[i]].emplace_back(ru[i]);
		}
		flag=1; for(int i=2;i<=n;i++) col[i]=-1; getcol(1);
		if(!flag){
			for(int i=1;i<=K;i++)
				cnt[c[i]][c[i]]++;
		}
		else{
			for(int i=1;i<=K;i++)
				cnt[c[i]][col[x[i]]]++;
		}
		cout<<maxw*(cnt[0][0]*cnt[1][1]+cnt[0][1]*cnt[1][0])<<'\n';
	}
}
namespace subtask2{
	int cur,val[N],id[N],f[N][N][N],ans; vector<pii>e[N];
	struct Go{
		int x,c;
		bool operator < (const Go &a){ return x<a.x; }
	}a[N];
	inline void solve(){
		for(int i=1;i<=m;i++){
			e[ru[i]].emplace_back(rv[i],rw[i]);
			e[rv[i]].emplace_back(ru[i],rw[i]);
		}
		for(int i=1;i<=n;i++) if(deg[i]==1) cur=i;
		for(int i=1;i<n;i++){
			id[cur]=i;
			if(!id[e[cur][0].first]) val[i+1]=e[cur][0].second,cur=e[cur][0].first;
			else val[i+1]=e[cur][1].second,cur=e[cur][1].first;
		}	id[cur]=n;
		for(int i=1;i<=K;i++)
			a[i]={id[x[i]],c[i]};
		sort(a+1,a+K+1); a[K+1].x=inf;
		for(int i=1;i<=n;i++)
			for(int l=1;l<=K;l++)
				for(int r=l;r<=K;r++)
					f[i][l][r]=(l==1?0:-inf);
		for(int i=1;i<=n;i++){
			for(int l=1;l<=K;l++)
				for(int r=l,x=0,y=0;r<=K;r++){
					if((a[r].x&1)!=(a[l].x&1)||f[i][l][r]==-inf) break;
					if(!a[r].c) x++; else y++;
					for(int j=i+1;j<=min(n,a[r+1].x-a[r].x+i);j++){
						if((a[r+1].x-j&1)!=(a[r].x-i&1)) continue;
						for(int rr=r+1,xx=0,yy=0;rr<=K;rr++){
							if((a[rr].x&1)!=(a[r+1].x&1)) break;
							if(!a[rr].c) xx++; else yy++;
							chkmax(f[j][r+1][rr],f[i][l][r]+(j==i+1)*(x*yy+y*xx)*val[j]);
						}
					}
				}
		}
		for(int i=1;i<=n;i++)
			for(int l=1;l<=K;l++)
				chkmax(ans,f[i][l][K]);
		cout<<ans<<'\n';
	}
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin>>n>>m>>K;
	for(int i=1;i<=K;i++) cin>>x[i]>>c[i];
	for(int i=1;i<=m;i++) cin>>ru[i]>>rv[i]>>rw[i],deg[ru[i]]++,deg[rv[i]]++;
	if(m>=n||*max_element(deg+1,deg+n+1)>2) subtask1::solve();
	else subtask2::solve();
	return 0;
}
```
