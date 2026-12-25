考虑先预处理两个数组 $a_{l,r},b_{l,r}$ 分别表示 $t_{[l,r]}$ 在 $r$ 之后和在 $l$ 之前最近的出现位置，对于当前截取的子串 $[l,r]$，就可以 $O(1)$ 判断 $[l,i]/[i,r]$ 是否可以截断。

有一个显然的区间 dp，设 $f_{l,r}$ 为截取得到 $t_{[l,r]}$ 的最小次数，每次暴力枚举下一次断点转移，这是 $O(n^3)$ 的，但是我们注意到每次的最小次数变化量为 $1$，所以把 dp 扬了，换成 bfs，这样我们的复杂度就是状态数的 $O(n^2)$ 了。

显然不行啊，bfs 枚举下一个状态还是 $O(n^3)$ 的，但是我们发现有大量状态被重复遍历了，考虑用并查集把所有已达状态缩起来，保证每个状态至多只会被访问到一次，复杂度就正确了。

考虑预处理怎么做，直接扫，维护前后缀哈希值即可，但是常数很大。我们可以按照 $len$ 的顺序枚举，这样就可以把哈希表中的元素个数降到 $O(n)$，速度也可以大大提升。然后发现空间爆了，把 $\text{int}$ 换成 $\text{short}$ 就好。最后复杂度是 $O(n^2)$，我跑的很极限。


```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <queue>
#define mod 9191891
#define ll unsigned long long
using namespace std;

int n,m,cnt;
ll hs[5005];
ll bin[5005];
char t[5005];
char s[5005];
short a[5005][5005];
short b[5005][5005];
short f[5005][5005];
short h[9191891];
struct node{ll h;int v,nxt;}edge[5005];
struct DSU{
	short fa[5005];
	inline int Find(int x){return fa[x]==x?x:fa[x]=Find(fa[x]);}
}L[5005],R[5005];
queue <pair <int,int>> q;

inline ll get(int l,int r){return hs[r]-hs[l-1]*bin[r-l+1];}

inline int Find(ll x){
	for(int i=h[x%mod];i;i=edge[i].nxt)
		if(edge[i].h==x) return i;
	return 0;
}

inline void add(ll x,int k){
	int xx=Find(x);
	if(xx) edge[xx].v=k;
	else{
		edge[++cnt]={x,k,h[x%mod]};
		h[x%mod]=cnt;
	}
	return ;
}

inline void upd(int l,int r,int x){
	f[l][r]=x;
	R[r].fa[l]=l+1;
	L[l].fa[r]=r-1;
	q.push({l,r});
	return ;
}

signed main(){
	// freopen("qwq.in","r",stdin);
	scanf("%s",t+1);
	scanf("%s",s+1);
	n=strlen(t+1),m=strlen(s+1);
	ll hh=0;
	for(int i=1;i<=m;i++) hh=hh*131+s[i];
	bin[0]=1;
	for(int i=1;i<=n;i++) bin[i]=bin[i-1]*131,hs[i]=hs[i-1]*131+t[i];
	for(int len=1;len<=n;len++){
		for(int i=n-len+1;i>=len;i--){
			int v=Find(get(i-len+1,i));
			if(v) a[i-len+1][i]=edge[v].v;
			add(get(i,i+len-1),i+len-1);
		}
		while(cnt) h[edge[cnt].h%mod]=0,cnt--;
		for(int i=len;i<=n-len+1;i++){
			int v=Find(get(i,i+len-1));
			if(v) b[i][i+len-1]=edge[v].v;
			add(get(i-len+1,i),i-len+1);
		}
		while(cnt) h[edge[cnt].h%mod]=0,cnt--;
	}
	q.push({1,n});
	for(int i=1;i<=n;i++){
		for(int j=1;j<=i;j++) R[i].fa[j]=j;
		for(int j=i;j<=n;j++) L[i].fa[j]=j;
	}
	memset(f,-1,sizeof(f));
	f[1][n]=0;
	while(!q.empty()){
		int l=q.front().first,r=q.front().second;
		q.pop();
		if(r-l+1<=m) continue;
		int u;
		u=R[r].Find(l+1);
		while(u<=r&&a[l][u-1]&&a[l][u-1]<=r){
			upd(u,r,f[l][r]+1);
			u=R[r].Find(u+1);
		}
		u=L[l].Find(r-1);
		while(u>=l&&b[u+1][r]&&b[u+1][r]>=l){
			upd(l,u,f[l][r]+1);
			u=L[l].Find(u-1);
		}
	}
	short ans=1e4;
	for(int i=1;i+m-1<=n;i++) if(get(i,i+m-1)==hh) ans=min(ans,f[i][i+m-1]);
	printf("%hd\n",ans==1e4?-1:ans);

	return 0;
}

```
