### [P11896 「LAOI-9」此方的座位](https://www.luogu.com.cn/problem/P11896)

前置知识：李超线段树。

看起来非常吓人的题面。

“降噪器”的作用等价于以一个特定的方式更改一个一次函数。也就是说，设距离噪音位置最近的前一个降噪器位置为 $pre$，后一个为 $nxt$，那么只要在 $(1,pre),(pre,x)(x,nxt),(nxt,n)$ 分别插入对应的一次函数即可。

图像的话类似这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/rxoj9ulo.png)

具体的斜率和截距随便手推一下。

$pre,nxt$ 相当于 $x$ 在降噪器位置集合的前驱和后继，这个集合同时还需要支持插入和删除。set 简单维护。

问题转化为，每次插入一条线段（一次函数），查询最大的 $f(x)$。李超线段树板子。

时间复杂度 $O(n\log^2 n)$。

#### code

要记得有一个“发出噪音位置破坏降噪器”的奇怪条件。

注意函数值负值域比较大，所以如果需要使用（而不只是输出，只输出的话一直跟 $0$ 取 $\max$ 就可以了）函数值的话要开 `long long`。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=100004,maxd=(maxn<<2);
const int inf=1e9+1121,inf_=-inf;
int n,m;
int a[maxn];
set <int> dev;
struct lin{int k;ll b;inline ll f(int x){return 1ll*k*x+b;}};
inline bool cmp(lin i,lin j,int x){return i.f(x)>j.f(x);}
namespace Segtree{
	lin ans[maxd];
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mid (l+r>>1)
	#define pp p,l,r
	#define lsp ls,l,mid
	#define rsp rs,mid+1,r
	#define P int p,int l,int r
	void ins(P,lin L){
		bool fl=cmp(L,ans[p],l),fm=cmp(L,ans[p],mid);
		(fm)&&(swap(ans[p],L),1121);if(l==r) return;
		(fl^fm)?ins(lsp,L):ins(rsp,L);
	}
	#define alli ql<=l&&r<=qr
	void upd(P,int ql,int qr,lin L){
		if(alli) return ins(pp,L);
		(ql<=mid)&&(upd(lsp,ql,qr,L),1121);(mid<qr)&&(upd(rsp,ql,qr,L),1121);
	}
	int qry(P,int x){return max((int)ans[p].f(x),(l==r)?0:((x<=mid)?qry(lsp,x):qry(rsp,x)));}
	#define allt 1,1,n
}using namespace Segtree;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];dev.insert(0),dev.insert(n+1);
	for(int i=1,x;i<=n;i++){cin>>x;(x)&&(dev.insert(i),1121);}
	for(int i=1,op,x,y,o=0;i<=m;i++){
		cin>>op>>x;x=(x+o-1)%n+1;
		if(op==1){
			cin>>y;
			(dev.find(x)!=dev.end())&&(dev.erase(x),418);
			int pre=max(1,*(--dev.lower_bound(x))),nxt=min(n,*(dev.upper_bound(x)));
			lin cur;
			cur=(lin){a[x],y-1ll*a[x]*x};upd(allt,pre,x,cur);
			cur=(lin){2*a[x],cur.f(pre)-2ll*a[x]*pre};upd(allt,1,pre,cur);
			cur=(lin){-a[x],y+1ll*a[x]*x};upd(allt,x,nxt,cur);
			cur=(lin){-2*a[x],cur.f(nxt)+2ll*a[x]*nxt};upd(allt,nxt,n,cur);
		}
		else if(op==2){o=qry(allt,x);cout<<o<<'\n';}
		else dev.insert(x);
	}
	return 0;
}
```
