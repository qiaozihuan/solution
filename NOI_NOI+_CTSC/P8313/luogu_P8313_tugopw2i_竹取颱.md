题意：给定一个序列，求存在绝对众数的区间个数。

题解：不难发现区间的绝对众数唯一。我们枚举绝对众数为 $ x $，将序列中所有的 $ x $ 标记为 $ 1 $，其余的标记为 $ -1 $。那么一个区间的绝对众数为 $ x $ 等价于区间内所有数的和 $ >0 $。

于是我们可以搞个前缀和，每次新加入一个数，设当前前缀和为 $ y $，则之前所有前缀和 $ <y $ 的地方与当前位置的形成的区间的绝对众数都是 $ x $。

直接做能做到 $ O(n^2) $，但是无法通过。

观察到对于所有的 $ x $，被标记为 $ 1 $ 的地方只会出现 $ O(n) $ 次，但是被标记为 $ -1 $ 的地方却会频繁出现。不如考虑将一段连续的 $ -1 $ 合并转移。具体来说，开个值域上的线段树，在 $ p $ 的维护前缀和为 $ p $ 的个数。对于加入一个 $ 1 $ 操作，是平凡的。对于加入一段 $ -1 $ 操作，以他们为左端点的贡献也是平凡的，只需要考虑以他们为右端点的贡献即可。

设这个 $ -1 $ 段的长度为 $ l $，发现这个贡献是形如靠左的一段 $ +l $，中间的长为 $ l $ 的一段依次 $ +l-1,+l-2,\dots,+0 $。这就好办了，我们再在线段树上维护一个下标乘个数的值，就可以做了。时间复杂度为 $ O(n\log n) $。

细节还挺多的，具体看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pii pair<ll,ll>
#define mp make_pair
#define fi first
#define se second
#define pb push_back
const ll N=2e5+10;
inline ll read(){
	ll a=0,x=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')	x=-x;
		c=getchar();
	}
	while(isdigit(c)){
		a=a*10+c-'0';
		c=getchar();
	}
	return a*x;
}
struct node{
	ll cnt,ids;
}tmp;
struct SEG{//warning warning线段树左端点从0开始 
	node t[N<<3];
	ll tag[N<<3];
	#define ls (nw<<1)
	#define rs ((nw<<1)|1)
	#define mid ((l+r)>>1)
	node merge(node l,node r){
		node res;
		res.cnt=l.cnt+r.cnt;
		res.ids=l.ids+r.ids;
		return res;
	}
	void pushup(ll nw){
		t[nw]=merge(t[ls],t[rs]);
	}
	void pushd(ll nw,ll val,ll l,ll r){
		tag[nw]+=val;
		t[nw].cnt+=val*(r-l+1);
		t[nw].ids+=(r+l)*(r-l+1)/2*val;
	}
	void pushdown(ll nw,ll l,ll r){
		if(tag[nw]){
			pushd(ls,tag[nw],l,mid);
			pushd(rs,tag[nw],mid+1,r);
			tag[nw]=0;
		}
	}
	void update(ll nw,ll l,ll r,ll x,ll y,ll v){
		if(x<=l&&r<=y){
			pushd(nw,v,l,r);
			return;
		}
		pushdown(nw,l,r);
		if(x<=mid)	update(ls,l,mid,x,y,v);
		if(y>mid)	update(rs,mid+1,r,x,y,v);
		pushup(nw);
	}
	node query(ll nw,ll l,ll r,ll x,ll y){//区间查询前缀和之和 
		if(x<=l&&r<=y){
			return t[nw];
		}
		pushdown(nw,l,r);
		if(y<=mid)	return query(ls,l,mid,x,y);
		if(x>mid)	return query(rs,mid+1,r,x,y);
		return merge(query(ls,l,mid,x,y),query(rs,mid+1,r,x,y));
	}
}T;
vector<ll> c[N]; 
ll n,v,a[N],dsc[N];
ll ans=0;
signed main(){
	n=read();
	for(ll i=1;i<=n;i++){
		a[i]=read();
		dsc[i]=a[i];
	}
	sort(dsc+1,dsc+n+1);
	v=unique(dsc+1,dsc+n+1)-dsc-1;
	for(ll i=1;i<=n;i++){
		a[i]=lower_bound(dsc+1,dsc+v+1,a[i])-dsc;
		c[a[i]].push_back(i);
	}
	T.update(1,0,2*n,n,n,1);
	for(ll i=1;i<=v;i++){
		c[i].push_back(n+1);
		for(ll j=0,cur=0,lst=0;j<(ll)(c[i].size());j++){
			if(c[i][j]-1!=lst){
				ll len=c[i][j]-lst-1;
				//加入一段lst+1到c[i]-1的-1
				if(len>1){
					tmp=T.query(1,0,2*n,n+cur-len,n+cur-2);
					ans+=(n+cur-1)*tmp.cnt-tmp.ids;
				}
				tmp=T.query(1,0,2*n,0,n+cur-len-1);
				ans+=tmp.cnt*len;
				T.update(1,0,2*n,n+cur-len,n+cur-1,1);
				cur-=len;
			}
			if(c[i][j]==n+1)	break;
			lst=c[i][j];
			tmp=T.query(1,0,2*n,0,n+cur);
			ans+=tmp.cnt;
			cur++;
			T.update(1,0,2*n,n+cur,n+cur,1);
		}
		for(ll j=0,cur=0,lst=0;j<(ll)(c[i].size());j++){
			if(c[i][j]-1!=lst){
				ll len=c[i][j]-lst-1;
				T.update(1,0,2*n,n+cur-len,n+cur-1,-1);
				cur-=len;
			}
			if(c[i][j]==n+1)	break;
			lst=c[i][j];cur++;
			T.update(1,0,2*n,n+cur,n+cur,-1);
		}
	}
	printf("%lld\n",ans); 
	return 0;
}
```

为什么突然写这篇题解呢，熟悉我的人知道我是基本不写 luogu 题解的。所以说是为什么呢？是为什么呢？

2023.11.13
