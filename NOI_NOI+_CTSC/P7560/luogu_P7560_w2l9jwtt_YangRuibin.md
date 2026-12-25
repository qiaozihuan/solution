校内模拟赛搬了这个题。

首先，由于每次加入的人数不一样，对不齐，很难受。于是每次加入，我们给全局新增一个版本 $tot$，对应上 $C_i$，但只给 $[L,R]$ 的位置赋人数 $k$ 的权重。这样，我们就可以在主席树上二分，去查询第 $x$ 家店，在第几次“增加”操作的时候人数到达了 $b$ 个人。

删除操作怎么办？我们用相对的思想，删掉 $k$ 个人，就是把这家店的“第 $0$ 个人”的人数基底增加 $k$，但不能超过当前总数。

场上我胡了一个最坏单次 $O(n)$ 的乱搞的线段树，去维护每家店的人数基底是多少，只拿了 46 分。场下经 DeepSeek 卡常后能拿到 68 分。

那么 DeepSeek 是怎么优化的呢？它不是维护“当前基底”与“总人数”，而是维护“当前基底再增加多少，就与当前总人数一样了”。这样子不同的段更容易并到一起。

这样子转换后，每次删除就相当于先区间减，再对 $0$ 取 max。

于是用吉司机线段树维护就好了。

以下是代码（其中吉司机线段树是 DeepSeek 写的）。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=25e4+5;
int n,m,q;
struct HJTtree{
	struct pos{
		int l,r;
		ll lazy;
	}a[N*20*4];
	int cnt;
	int add(int now,int l,int r,int L,int R,ll k)
	{
		int p=++cnt;a[p]=a[now];
		if(L<=l&&r<=R)
		{
			a[p].lazy+=k;return p;
		}
		int mid=(l+r)>>1;
		if(L<=mid)a[p].l=add(a[now].l,l,mid,L,R,k);
		if(mid<R)a[p].r=add(a[now].r,mid+1,r,L,R,k);
		return p;
	}
	ll ask(int p,int q,int l,int r,int x)
	{
		if(l==r)return a[q].lazy-a[p].lazy;
		int mid=(l+r)>>1;
		if(x<=mid)return ask(a[p].l,a[q].l,l,mid,x)+a[q].lazy-a[p].lazy;
		else return ask(a[p].r,a[q].r,mid+1,r,x)+a[q].lazy-a[p].lazy;
	}
}t;
const ll INF = 4e18;

struct tree{
    struct pos{
        ll mn, se, mx; // 最小值，次小值，最大值
        int cnt;       // 最小值个数
        ll add;        // 区间加标记
    }a[N*4];

    void build(int p,int l,int r){
        a[p].mn = 0;
        a[p].se = INF;
        a[p].mx = 0;
        a[p].cnt = r-l+1;
        a[p].add = 0;
        if(l==r) return;
        int mid=(l+r)>>1;
        build(p<<1,l,mid);
        build(p<<1|1,mid+1,r);
    }

    void pushup(int p){
        a[p].mx = max(a[p<<1].mx, a[p<<1|1].mx);
        if(a[p<<1].mn < a[p<<1|1].mn){
            a[p].mn = a[p<<1].mn;
            a[p].cnt = a[p<<1].cnt;
            a[p].se = min(a[p<<1].se, a[p<<1|1].mn);
        } else if(a[p<<1].mn > a[p<<1|1].mn){
            a[p].mn = a[p<<1|1].mn;
            a[p].cnt = a[p<<1|1].cnt;
            a[p].se = min(a[p<<1].mn, a[p<<1|1].se);
        } else {
            a[p].mn = a[p<<1].mn;
            a[p].cnt = a[p<<1].cnt + a[p<<1|1].cnt;
            a[p].se = min(a[p<<1].se, a[p<<1|1].se);
        }
    }

    void update_add(int p, ll k){
        a[p].mn += k;
        if(a[p].se < INF/2) a[p].se += k;
        a[p].mx += k;
        a[p].add += k;
    }

    void pushdown(int p){
        if(a[p].add != 0){
            update_add(p<<1, a[p].add);
            update_add(p<<1|1, a[p].add);
            a[p].add = 0;
        }
        if(a[p<<1].mn < a[p].mn){
            ll x = a[p].mn;
            if(x < a[p<<1].se){
                a[p<<1].mn = x;
                a[p<<1].mx = max(a[p<<1].mx, x);
            }
        }
        if(a[p<<1|1].mn < a[p].mn){
            ll x = a[p].mn;
            if(x < a[p<<1|1].se){
                a[p<<1|1].mn = x;
                a[p<<1|1].mx = max(a[p<<1|1].mx, x);
            }
        }
    }

    void add(int p,int l,int r,int L,int R,ll k){
        if(L<=l&&r<=R){
            update_add(p, k);
            return;
        }
        pushdown(p);
        int mid=(l+r)>>1;
        if(L<=mid) add(p<<1,l,mid,L,R,k);
        if(mid<R) add(p<<1|1,mid+1,r,L,R,k);
        pushup(p);
    }

    void chmax(int p,int l,int r,int L,int R,ll x){
        if(L<=l&&r<=R){
            if(x <= a[p].mn) return;
            if(x < a[p].se){
                a[p].mn = x;
                a[p].mx = max(a[p].mx, x);
                return;
            }
            if(l==r){
                a[p].mn = max(a[p].mn, x);
                a[p].mx = a[p].mn;
                return;
            }
        }
        if(l==r) return;
        pushdown(p);
        int mid=(l+r)>>1;
        if(L<=mid) chmax(p<<1,l,mid,L,R,x);
        if(mid<R) chmax(p<<1|1,mid+1,r,L,R,x);
        pushup(p);
    }

    ll ask(int p,int l,int r,int x){
        if(l==r) return a[p].mn;
        pushdown(p);
        int mid=(l+r)>>1;
        if(x<=mid) return ask(p<<1,l,mid,x);
        else return ask(p<<1|1,mid+1,r,x);
    }
}t2;
int rt[N],C[N],tot,st[N];
int main()
{
	scanf("%d%d%d",&n,&m,&q);
	t2.build(1, 1, n);
	ll o,x,y,c,k;
	for(int i=1;i<=q;i++)
	{
		scanf("%lld",&o);
		if(o==1)
		{
			scanf("%lld%lld%lld%lld",&x,&y,&c,&k);
			C[++tot]=c;
			rt[tot]=t.add(rt[tot-1],1,n,x,y,k);
			t2.add(1,1,n,x,y,k);
		}
		else if(o==2)
		{
			scanf("%lld%lld%lld",&x,&y,&k);
			t2.add(1,1,n,x,y,-k);
			t2.chmax(1,1,n,x,y,0);
		}
		else
		{
			scanf("%lld%lld",&x,&y);
			ll len_A = t2.ask(1,1,n,x);
			ll total_add = t.ask(rt[0], rt[tot], 1,n,x);
			ll total_del = total_add - len_A;
			y += total_del;
			int ind=-1;
			for(int i=1<<__lg(tot+1);i;i>>=1)
				if(ind+i<=tot&&t.ask(rt[0],rt[ind+i],1,n,x)<y)
					ind+=i;
			++ind;
			if(ind>tot)puts("0");
			else printf("%d\n",C[ind]);
		}
	}
	return 0;
}
```
