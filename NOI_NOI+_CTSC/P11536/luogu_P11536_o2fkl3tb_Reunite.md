学习了一下高妙的单 $\log$ 做法。

考虑扫描线，扫描右端点，考虑依次加入线段和询问。我们维护 $R_i$ 为使用 $l_x\ge i$ 的线段当前 $[i,R_i]$ 能被完全覆盖，那么询问只需要单点查询。考虑线段树，注意不需要信息可并性，只需要快速更新即可。

加入线段 $[l,r]$，对 $R_i$ 的影响即为对 $R_i\ge l-1$ 且 $i\le l_i$ 的 $i$，$R_i\leftarrow r$。考虑维护二元懒惰标记 $(lf,rt)$，表示要对区间内所有 $R_i\ge lf$ 的 $R_i\leftarrow rt$。现在问题在与合并懒惰标记，我们分情况讨论合并 $(lf,rt),(ll,rr)$：

- $rt\ge ll$ 此时显然可以直接合并，因为在第一个标记下传后 $R_i$ 一定合法，即变为 $(\min(lf,ll),rr)$。

- $rt<ll$ 此时一定不可以合并，因为中间会出现断层，那考虑被舍弃的 $(ll,rr)$ 后面会不会有用了，答案是否定的，因为这个断层一直存在，直到某一次后面重新满足 $rt\ge ll'$，但是因为 $r$ 的单调性以及线段树结构上祖先信息一定比子孙新，可以发现这个标记一定是不需要的。

然后就做完了，直接维护上述标记即可，注意初始化的一些细节。复杂度 $O((m+q)\log n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;

int n,m,q;
int ans[500005];
vector <int> g[500005];
vector <pair <int,int>> p[500005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

int lf[2000005];
int rt[2000005];

inline void down(int u,int l,int r){if(rt[u]>=l) lf[u]=min(lf[u],l),rt[u]=r;}

inline void pushdown(int u){
	down(u<<1,lf[u],rt[u]);
	down(u<<1|1,lf[u],rt[u]);
	lf[u]=rt[u]=1e9;
	return ;
}

inline void build(int u,int l,int r){
	lf[u]=rt[u]=1e9;
	if(l==r){lf[u]=rt[u]=l-1;return ;}
	int mid=(l+r)>>1;
	build(u<<1,l,mid);
	build(u<<1|1,mid+1,r);
	return ;
}

inline void upd(int u,int l,int r,int L,int R,int ll,int rr){
	if(L<=l&&r<=R){down(u,ll,rr);return ;}
	int mid=(l+r)>>1;
	pushdown(u);
	if(L<=mid) upd(u<<1,l,mid,L,R,ll,rr);
	if(R>mid) upd(u<<1|1,mid+1,r,L,R,ll,rr);
	return ;
}

inline int qry(int u,int l,int r,int k){
	if(l==r) return rt[u];
	int mid=(l+r)>>1;
	pushdown(u);
	if(k<=mid) return qry(u<<1,l,mid,k);
	else return qry(u<<1|1,mid+1,r,k);
}

int main(){
	in(n),in(m),in(q);
	for(int i=1;i<=m;i++){
		int l,r;
		in(l),in(r);
		g[r].emplace_back(l);
	}
	for(int i=1;i<=q;i++){
		int l,r;
		in(l),in(r);
		p[r].push_back({l,i});
	}
	build(1,1,n);
	for(int i=1;i<=n;i++){
		for(int l:g[i]) upd(1,1,n,1,l,l-1,i);
		for(auto tmp:p[i]) ans[tmp.second]=(qry(1,1,n,tmp.first)==i);
	}
	for(int i=1;i<=q;i++) puts(ans[i]?"YES":"NO");

	return 0;
}
```
