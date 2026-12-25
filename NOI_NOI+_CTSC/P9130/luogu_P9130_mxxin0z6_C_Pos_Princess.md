## 题解

我们想到用线段树维护，那么更改一个点可能会让后面区间的值改变，那么如何维护。

既然一个区间影响到了另一个区间，那我们不妨只维护左区间的数值，去更新根节点答案即可。

那每次修改操作是 $O(\log n)$ 的，计算贡献也是 $O(\log n)$ 的，总复杂度 $O(q\log^2n)$ 。

## 实现过程
维护四个值：

1. 吃饭的有几天；
2. 左区间贡献给右区间的有多少；
3. 右区间答案；
4. 总答案。


## 完整代码
```
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const int N = 2e7+10;
const int mod = 1e9+7;
const ll inv = 5e8+4;
const ll inf = 2e14+10;
struct node{
	ll l,r;
	ll val,siz,ans,out;	
	
}tr[N];
ll tot;
ll cal(ll l,ll r){
	return (l+r)%mod*((r-l+1)%mod)%mod*inv%mod;
}

ll supply(ll rt,ll l,ll r,ll x){
	
	if(!x) return tr[rt].ans;
	if(l== r) return l%mod;
	ll mid = l+r>>1;
	if(x<=mid-l+1-tr[tr[rt].l].siz) return (supply(tr[rt].l,l,mid,x)+tr[rt].val)%mod;
	return (cal(l,mid)+supply(tr[rt].r,mid+1,r,x-(mid-l+1-tr[tr[rt].l].siz)+tr[tr[rt].l].out));
}

void pushup(ll rt,ll l,ll r){
	
	ll mid= l+r>>1;
	tr[rt].siz = tr[tr[rt].l].siz+min(tr[tr[rt].r].siz+tr[tr[rt].l].out,r-mid);
	tr[rt].out = tr[tr[rt].r].out+max(tr[tr[rt].l].out+tr[tr[rt].r].siz-(r-mid),0ll);
	tr[rt].val = supply(tr[rt].r,mid+1,r,tr[tr[rt].l].out);
	tr[rt].ans = (tr[rt].val+tr[tr[rt].l].ans)%mod;
}

void update(ll &rt,ll l,ll r,ll x,ll k){
	
	if(!rt)rt = ++tot;
	if(l == r){
		if(!k){
			tr[rt].siz = tr[rt].ans = tr[rt].out = 0;
			return;
		}
		tr[rt].siz = 1,tr[rt].ans = l%mod,tr[rt].out = k-1;
		return;
	}
	ll mid = l+r>>1;
	if(x<=mid) update(tr[rt].l,l,mid,x,k);
	else update(tr[rt].r,mid+1,r,x,k);
	pushup(rt,l,r);
}

ll q,rt;

int main(){
	scanf("%lld",&q);
	while(q--){
		ll x,y;
		scanf("%lld%lld",&x,&y);
		update(rt,1,inf,x,y);
		printf("%lld\n",tr[rt].ans);
	}	
	
	
	return 0;
}
```
