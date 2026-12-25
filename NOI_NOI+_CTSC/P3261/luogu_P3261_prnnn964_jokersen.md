由于战斗力的变化只有 $+\times$，经过若干个城池的战斗力一定可以表示为 $x\to ax+b$。

考虑树剖，用线段树维护经过一个区间战斗力的变化、通过一个区间在开始最少需要的战斗力。

具体地，维护 $a,b,c$ 分别表示战斗力的变化为 $x\to ax+b$，最少需要的战斗力为 $c$。

合并区间时：

$x=a_r(a_lx+b_l)+b_r\rArr a=a_la_r,b=a_rb_l+b_r$。

$c=\max(c_l,\lceil\dfrac{c_r-b_l}{a_l}\rceil)$。

注意是从下往上跳，对应 dfs 序是逆序的，线段树维护的是一个区间从右到左的信息。

依次处理每个骑士，用树剖处理它向上走的过程，当遇到无法通过的区间时二分出它能通过的最远区间。

由于最后的二分只会出现一次，时间复杂度 $\mathcal O(n\log^2 n)$，卡卡就过了。

```cpp
#include<bits/stdc++.h>
#define N 300005
using namespace std;
using ll=long long;
vector<int>s[N];ll h[N],a[N];
int fa[N],dep[N],siz[N],top[N],hson[N];
int n,m,idx,op[N],dfn[N],inv[N],ans[N],cnt[N];
static ll Div(ll x,ll y){return x<0?x/y:(x+y-1)/y;}
struct Data{
	ll a,b,c;Data operator+(const Data &x){
		return {a*x.a,b*x.a+x.b,max(c,Div(x.c-b,a))};}
};
class SGT{
	#define l(i) ((i)<<1)
	#define r(i) ((i)<<1|1)
	private:Data tr[N<<2];
	public:
		void build(int x=1,int l=1,int r=n){
			if(l==r){
				int p=inv[l];
				tr[x]=op[p]?
				Data{a[p],0,h[p]}:
				Data{1,a[p],h[p]};
			}
			else{
				int mid=l+r>>1;
				build(l(x),l,mid);
				build(r(x),mid+1,r);
				tr[x]=tr[r(x)]+tr[l(x)];
			}
		}
		Data query(int ql,int qr,int x=1,int l=1,int r=n){
			if(ql<=l&&qr>=r) return tr[x];int mid=l+r>>1;
			if(ql<=mid&&qr<=mid) return query(ql,qr,l(x),l,mid);
			if(ql>mid&&qr>mid) return query(ql,qr,r(x),mid+1,r);
			return query(ql,qr,r(x),mid+1,r)+query(ql,qr,l(x),l,mid);
		}
}T;
void dfs(int x){
	dep[x]=dep[fa[x]]+1,siz[x]=1;
	for(auto p:s[x]){dfs(p),siz[x]+=siz[p];
		if(siz[p]>siz[hson[x]]) hson[x]=p;}
}
void dfs(int x,int t){
	top[inv[dfn[x]=++idx]=x]=t;
	if(hson[x]) dfs(hson[x],t);
	for(auto p:s[x]) if(p^hson[x]) dfs(p,p);
}
int query(int x,ll v){
	for(;x;x=fa[top[x]]){
		auto t=T.query(dfn[top[x]],dfn[x]);
		if(v>=t.c) v=t.a*v+t.b;
		else{
			if(v<h[x]) return cnt[x]++,dep[x];
			int l=dfn[top[x]],r=dfn[x];
			for(int mid=l+r>>1;l<=r;mid=l+r>>1)
				v<T.query(mid,dfn[x]).c?(l=mid+1):(r=mid-1);
			return r=inv[r],cnt[r]++,dep[r];
		}
	}return 0;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++) scanf("%lld",h+i);
	for(int i=2;i<=n;i++)
		scanf("%d%d%lld",fa+i,op+i,a+i),
		s[fa[i]].emplace_back(i);
	dfs(1),dfs(1,1);T.build();ll v;
	for(int i=1,x;i<=m;i++)
		scanf("%lld%d",&v,&x),
		ans[i]=dep[x]-query(x,v);
	for(int i=1;i<=n;i++) printf("%d\n",cnt[i]);
	for(int i=1;i<=m;i++) printf("%d\n",ans[i]);
	return 0;
}
```
