## 思路

首先，子树条件可以通过 $dfn$ 限制转化变成大小关系，然后我们就要对与每一个点 $x$ 统计满足以下条件的点 $y$ 的个数。

$$
\begin{cases}
r_y \le r_x \\
b_y \le b_x \\
dfn_x \le dfn_y \\
dfn_y \le dfn2_x
\end{cases}
$$

其中 $r,b$ 分别红星亮度，蓝星亮度，$dfn,dfn2$ 分别表示自身 dfs 序和子树中最大的 dfs 序。

由于四个条件，这看起来是一个“四维偏序”，然而我们发现有两个条件限制了同一个变量 $dfn_y$，而且把它限制在一个区间内，因此我们考虑用一个支持值域上区间查询的数据结构维护它。由于它的值域为 $[1,n]$，所以我们使用树状数组比较方便。

到这里，我们的思路已经比较明确，按照 $r$ 排序，用 cdq 分治解决掉 $b$ 和 $dfn$，其中 $dfn$ 用树状数组维护。

**注意**，在按照前两个关键字排序后，还要按照 $dfn$ 排序，让 $dfn$ 较小的节点排到后面，为了让子树内节点先被处理。

## Code

为了方便理解调试，使用了 `std::inplace_merge` 实现归并排序，因此复杂度为 $O(n \log^2n)$

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,u,v;
const int maxn=2e5+5;
vector<int> G[maxn];
int tot;
struct node{
	int r,b,id,dfn,dfn2;
	inline bool operator<(const node &tmp) const {
		return (r^tmp.r)?(r<tmp.r):((b^tmp.b)?b<tmp.b:dfn>tmp.dfn);
	}
}p[maxn];
int ans[maxn];
void dfs(int u,int fa){
	p[u].dfn=++tot;
	for(int v:G[u]) if(v^fa) dfs(v,u);
	p[u].dfn2=tot;
}
int trr[maxn];
void upd(int p,int x){
	while(p<=n) trr[p]+=x,p+=(p&-p);
}
int qry(int p){
	int res=0;
	while(p) res+=trr[p],p^=(p&-p);
	return res;
}
inline bool cmp(const node &a,const node &b){
	return a.b^b.b?a.b<b.b:a.dfn>b.dfn;
}
void cdq(int l,int r){
	if(l>=r) return;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	int p1,p2;
	for(p1=l,p2=mid+1;p2<=r;++p2){
		while(p1<=mid&&p[p1].b<=p[p2].b) upd(p[p1].dfn,1),++p1;
		ans[p[p2].id]+=qry(p[p2].dfn2)-qry(p[p2].dfn-1); 
	}
	while(--p1>=l) upd(p[p1].dfn,-1);
	inplace_merge(p+l,p+mid+1,p+r+1,cmp);
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<n;++i){
		scanf("%d%d",&u,&v);
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	for(int i=1;i<=n;++i) scanf("%d%d",&p[i].r,&p[i].b),p[i].id=i;
	dfs(1,0);
	sort(p+1,p+n+1);
	cdq(1,n);
	for(int i=1;i<=n;++i) ans[i]&&printf("%d\n",ans[i]);
}
```
