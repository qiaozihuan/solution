咋模拟赛啥都能有原题。

---

先 $x\leftarrow x-1$，把 $<x$ 转为 $\le x$。

因为有两两异或这个东西，直接丢到 trie 上考虑，从高位往低位钦定，假设我们现在正在决策 $r_1,r_2$ 为根两个子树内的集合，正在第 $d$ 层，前面 $d-1$ 位已经对 $x$ 二进制顶满，记为 $solve(r_1,r_2,d)$。

转移分几种情况：

- $2^d\in x$，此时这一位若选 $0$，则一定可以全选，若选 $1$，则限制还在，需要递归处理，即 $\max(solve(ls_{r_1},rs_{r_2},d-1)+solve(rs_{r_1},ls_{r_2},d-1), sz_{r_1},sz_{r_2})$。就是决策这一位填 $0/1$，既然选择 $1$，那两个子树错位是不影响的，因此第一段是加。

- $2^d \notin x$，此时这一位必须选 $0$，则为 $\max(solve(ls_{r_1},ls_{r_2},d-1),solve(rs_{r_1},rs_{r_2},d-1))$。

- $2^d\le x$，此时说明如果前面位 $\oplus$ 为 $0$，后面任意是 $0/1$ 都不会超过 $x$，可以直接选择决策 $\max(sz_{r_1},sz_{r_2})$，因为 trie 上 $\text{LCA}$ 保证前面异或全是蛋。

---

每次暴力转移是 $nm\log$ 的，但是注意到，每次修改只会最多修改叶子到根链上 $O(\log V)$ 个节点，那我们直接把这 $O(\log V)$ 个点拉出来重新 dp 一下，或者加个记忆化即可。

复杂度 $O((n+m) \log V)$。不知道为啥有人写那么长。

---

```cpp
#include <bits/stdc++.h>
#define int long long
#define N 200005
using namespace std;
int T,n,m,k,tot;
int a[N],f[N*60],mp[N*60],s[N*60],h[N*60][2];
void ins(int x,int d){
	int u=1;
	mp[1]=0;
	for(int i=59;~i;i--){
		int c=(x>>i)&1;
		if(!h[u][c]) h[u][c]=++tot;
		u=h[u][c];
		s[u]+=d;
		mp[u]=0;
	}
}
int solve(int X,int Y,int d){
	if(!X||!Y||d==-1) return X==Y?s[X]:s[X]+s[Y];
	int &ans=f[X];
	if(mp[X]&&mp[Y]) return ans;
	if((k>>d)&1){
		if(X==Y) ans=solve(h[X][0],h[X][1],d-1);
		else ans=max({solve(h[X][0],h[Y][1],d-1)+solve(h[X][1],h[Y][0],d-1),s[X],s[Y]});
	}
	else{
		ans=max(solve(h[X][0],h[Y][0],d-1),solve(h[X][1],h[Y][1],d-1));
		if((1ll<<d)<=k) ans=max({ans,s[X],s[Y]});
	}
	mp[X]=mp[Y]=1;
	return ans;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k;
	if(!k){while(m-->=0)puts("1");return 0;}
	tot=1;
	for(int i=1;i<=n;i++) cin>>a[i],ins(a[i],1);
	printf("%lld\n",solve(1,1,59));
	while(m--){int x,y;cin>>x>>y;ins(a[x],-1),ins(a[x]=y,1);printf("%lld\n",solve(1,1,59));}
}

```
