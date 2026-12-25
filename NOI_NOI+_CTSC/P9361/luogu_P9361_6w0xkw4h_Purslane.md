# Solution

首先，如果所有问题中 $x$ 都相同的话，那么这是一眼的后缀优化建图 + $01$ 最短路问题 ~~（回头给小朋友组模拟赛就这么干）~~。

但是一般非负边权图多源最短路在我能力范围内没有低于 $O(n^2 \log n)$ 的做法，显然无法通过本题。

考虑这题具有的特殊性质。一个点能转移到的，必定是某场比赛中被他 defeated 的人。我们下一步就是再从这个被 defeated 的人，转移到下一个又在某场比赛中被这个人打败的人。

如果我们知道了后面的这场比赛确切是那一场，那么就有一个很显然的贪心策略：我们在第一步找人的时候，要想办法是这个人在下一场比赛中排名尽可能考前。所以每一步事实上只有 $O(m)$ 个后继状态。

考虑使用倍增，求出每个点在 $2^k$ 步之后能使他在第 $j$ 场比赛中获得的最高排名是多少，依次合并转移即可。

复杂度 $O((n+q)m^2 \log n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e5+10;
int n,q,m,nxt[MAXN][20][6],p[MAXN][6],rev[MAXN][6];
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) ffor(j,1,n) cin>>p[j][i],rev[p[j][i]][i]=j;
	ffor(op,1,m) {
		ffor(i,1,n) nxt[i][0][op]=n+1;
		ffor(psl,1,m) {int lst=n+1;roff(i,n,1) lst=min(lst,rev[p[i][psl]][op]),nxt[p[i][psl]][0][op]=min(nxt[p[i][psl]][0][op],lst);}
	}
	ffor(len,1,19) {
		ffor(i,1,n) {
			ffor(op,1,m) nxt[i][len][op]=n+1;
			ffor(op,1,m) ffor(tmp,1,m) nxt[i][len][op]=min(nxt[i][len][op],nxt[p[nxt[i][len-1][tmp]][tmp]][len-1][op]);		
		}
	}
	cin>>q;
	ffor(i,1,q) {
		int x,y; cin>>x>>y; int flg=0;
		ffor(j,1,m) flg|=(rev[x][j]<rev[y][j]);
		if(flg) {cout<<1<<'\n';continue ;}
		int f[6],g[6],ans=0;
		ffor(j,1,m) f[j]=rev[x][j];
		roff(st,19,0) {
			int flg=0;
			ffor(j,1,m) g[j]=n+1;
			ffor(j,1,m) ffor(op,1,m) g[j]=min(g[j],nxt[p[f[op]][op]][st][j]);
			ffor(j,1,m) flg|=(g[j]<=rev[y][j]);
			if(!flg) {ans+=(1<<st);ffor(j,1,m) f[j]=g[j];}
		}
		if(ans==(1<<20)-1) cout<<-1<<'\n';
		else cout<<ans+2<<'\n';
	}
	return 0;
}
```
