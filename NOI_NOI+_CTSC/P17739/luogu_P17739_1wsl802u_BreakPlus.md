完全不一样的做法，快来欣赏。

按 $b$ 升序排序。
设留下的物品中，$b$ 最大的位置是 $j$，次大的位置是 $i$。

Amy 拿 $j$ 时，Bob 拿 $i$。
Amy 拿其他物品时，Bob 拿 $j$。
因此额外留下的 $k=n-m-2$ 个物品，
只需从 $i$ 前面挑 $a$ 最小的 $k$ 个。

设 $A_k(i-1)$ 为该前缀第 $k$ 小的 $a$，则得分为
$$
F_k(i,j)=\max(a_j-b_i,\ a_i-b_j,\ A_k(i-1)-b_j).
$$
前缀第 $k$ 小用主席树查询。$k=0$ 时忽略最后一项。

按 $a$ 从大到小删点，收集在 $b$ 序上曾经相邻的点对。
$(i,j)$ 一定在某个时刻是邻居，每删一个点至多产生一对新邻居，所以只有 $O(n)$ 对候选的 $(i,j)$。

**省流：接下来决策单调性就好了。下面是证明。**

只有次大位置 $i$ 决定可选前缀，因此候选按 $(i,j)$ 排序。
设 $k<\ell$ 的最右最优决策分别为 $(i,j)$ 和 $(u,v)$。
反设 $(i,j)>(u,v)$，则 $i\ge u$。
记 $\ell$ 的最优值为 $t$。
从 $\ell$ 的方案里少留一些额外物品，可知 $k$ 的最优值也不超过 $t$。

- 若 $j\ge v$，把 $(u,v)$ 的 $\ell$ 个额外物品交给 $(i,j)$。
  它们都在 $i$ 前，且减去的 $b_j$ 至少和 $b_v$ 一样大。
  两个端点的得分也都不超过 $t$，所以这个方案的得分至多为 $t$。
- 若 $j<v$，则 $i>u$。把 $(u,v)$ 的次大位置换成 $i$。
  额外物品照旧，且 $a_v-b_i\le a_v-b_u$、$a_i-b_v\le a_i-b_j$。
  所以得分至多为 $t$。若 $(i,v)$ 没有被保留，就继续右移次大位置。

两种情况都找到了比 $(u,v)$ 更靠右的最优决策，矛盾。
因此最右最优决策单调，可以做决策分治。

时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$。

```cpp
// created time: 2026-11-20 16:14:57
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
inline ll read(){
	ll x=0, f=1; int ch=getchar();
	while(ch<'0' || ch>'9') { if(ch=='-') f=-1; ch=getchar(); }
	while(ch>='0' && ch<='9') x=x*10+ch-'0', ch=getchar();
	return x*f;
}
int n;
struct Node{
	int a,b,i;
}s[300005];

int stk[300005],tp,prv[300005],nxt[300005];
int val[300005],ans[300005];

pair<int,int> p[600005];
#define mid ((l+r)>>1)
namespace ds{
	const int M=1e7;
	int sum[M],lc[M],rc[M],cnt;
	void update(int b,int &p,int l,int r,int x){
		sum[p=++cnt]=sum[b]+1;
		if(l==r)return;
		lc[p]=lc[b],rc[p]=rc[b];
		if(x<=mid)update(lc[b],lc[p],l,mid,x);
		else update(rc[b],rc[p],mid+1,r,x);
	}
	int query(int p,int l,int r,int k){
		if(l==r) return l;
		if(sum[lc[p]]>=k) return query(lc[p],l,mid,k);
		else return query(rc[p],mid+1,r,k-sum[lc[p]]);
	}
}
int rt[300005];
int calc(int o,int k){
	auto [i,j]=p[o];
	if(i-1<k)return 2.1e9;
	int sb=ds::query(rt[i-1],0,n,k);
	int ret=max(s[j].a-s[i].b,max(s[i].a,val[sb])-s[j].b);
	return ret;
}
void solve(int l,int r,int ql,int qr){
	if(l>r)return;
	ans[mid]=2.1e9;
	int jc=-1;
	for(int i=ql;i<=qr;i++){
		int tmp=calc(i,mid);
		if(tmp<=ans[mid]){
			ans[mid]=tmp;
			jc=i;
		}
	}
	solve(l,mid-1,ql,jc);
	solve(mid+1,r,jc,qr);
}
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		int a=read(),b=read();
		s[i]={a,b};
	}
	sort(s+1,s+n+1,[](Node A,Node B){ return A.a<B.a; });
	for(int i=1;i<=n;i++)s[i].i=i,val[i]=s[i].a;
	sort(s+1,s+n+1,[](Node A,Node B){ return A.b<B.b; });

	for(int i=1;i<=n;i++)
		ds::update(rt[i-1],rt[i],0,n,s[i].i);
		
	for(int i=1;i<=n;i++){
		#define v(x) s[x].i
		while(tp&&v(stk[tp])>v(i)) nxt[stk[tp--]]=i;
		if(tp)prv[i]=stk[tp];
		stk[++tp]=i;
		#undef v
	}

	int m=0;
	for(int i=1;i<=n;i++){
		if(nxt[i])p[++m]={i,nxt[i]};
		if(prv[i])p[++m]={prv[i],i};
	}
	sort(p+1,p+m+1);
	solve(0,n-2,1,m);
	for(int i=0;i<=n-2;i++)
		printf("%d\n",ans[n-2-i]);
}
```
