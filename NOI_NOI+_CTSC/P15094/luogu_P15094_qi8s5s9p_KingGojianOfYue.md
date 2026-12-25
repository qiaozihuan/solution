感谢 @[pystraf11](luogu://user/1068414) 帮忙开大时限，最终也是让带修莫队卡过了（ps：已经跑到两秒内了）。

由于非常好想，主要说一下是如何卡的：

- 移动指针中写 `define`，不要用 `if`，尽量不要用三目；

- 奇偶排序可以提升 $20\%$ 左右的速度；

- 瞎调块长；

- `sort` 离散化似乎比 `gp_hash_table` 慢不少。

代码：

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
using namespace std;
constexpr int N=3e5+5;
int block;
bitset<N+N>w;int ans[N],cnt[N<<1],nowans;
struct query{int l,r,t,id;}q[N];
struct update{int x,y;}u[N];int ucnt,qcnt;
int n,m,bl[N],a[N];
auto cmp=[](const query &x,const query &y)->bool{
	if(bl[x.l]!=bl[y.l])return x.l<y.l;
	if(bl[x.r]!=bl[y.r])return bl[x.l]&1?x.r>y.r:x.r<y.r;
	return bl[x.r]&1?x.t>y.t:x.t<y.t;
};
__gnu_pbds::gp_hash_table<int,int>ma;int mid=0;
int l=1,r=0,t=0;
#define ins(x) nowans+=(!cnt[x]++&w[x])
#define rem(x) nowans-=(!--cnt[x]&w[x])
#define upd(c)\
	(u[c].x)?(swap(a[u[c].x],u[c].y),l<=u[c].x&&u[c].x<=r&&(rem(u[c].y),ins(a[u[c].x]))):\
	(w.flip(u[c].y),cnt[u[c].y]&&(nowans+=w[u[c].y]-!w[u[c].y]))
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;for(int i=1;i<=n;++i)cin>>a[i],a[i]=ma[a[i]]?ma[a[i]]:(ma[a[i]]=++mid);w.set();
	for(int i=1,op,x,y;i<=m;++i){
		cin>>op;switch(op){
			case 1:cin>>y,u[++ucnt]=update{0,ma[y]?ma[y]:(ma[y]=++mid)};break;
			case 2:cin>>x>>y,++qcnt,q[qcnt]=query{x,y,ucnt,qcnt};break;
			case 3:cin>>x>>y,u[++ucnt]=update{x,ma[y]?ma[y]:(ma[y]=++mid)};break;
		}
	}
	block=sqrt(n)*pow(ucnt+2,1.0/4.5)+1;if(ucnt>=qcnt*1.5)block=13000;
	for(int i=1;i<=n;++i)bl[i]=i/block;
	sort(q+1,q+qcnt+1,cmp);
	for(int i=1;i<=qcnt;++i){
		while(l>q[i].l)--l,ins(a[l]);
		while(r<q[i].r)++r,ins(a[r]);
		while(l<q[i].l)rem(a[l]),++l;
		while(r>q[i].r)rem(a[r]),--r;
		while(t<q[i].t)++t,upd(t);
		while(t>q[i].t)upd(t),--t;
		ans[q[i].id]=nowans;
	}
	for(int i=1;i<=qcnt;++i)cout<<ans[i]<<'\n';
	return 0;
}
```
