这是一道~~可癌的毒瘤~~数据结构题。

### 前置知识

- [平衡树](https://oi.wiki/ds/treap/)

### 思路

这里就不讲平衡树了，讲一下可复制的平衡树，我们考虑在会修改原来节点的情况下复制一下当前节点，修改就在复制出来的节点上进行修改，我们在什么情况下会需要修改原来节点呢？我们发现在 `pushdown`、`split`、`merge` 以及增加权值与复制时会需要修改原来的节点，这里讲一下为什么分裂和合并需要修改当前节点，因为分裂和合并需要修改节点的左儿子和右儿子。

然后就简单了，我们考虑区间加，区间赋值，区间查询直接暴力拆分、合并即可。

接下来我们发现内存会炸，所以我们设定一个阈值，当节点数超过阈值时就暴力地将原数弄下来，再暴力地建树即可，这个阈值需要设置地较大，也不能太大，否则会超时，我的代码平衡树开了 $3600005$，阈值设置成了 $2800000$。

接下来就通过了，期望（因为 fhq-treap 的时间复杂度是依靠随机数的）时间复杂度 $O(q \log n)$。

### Code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 100005
using namespace std;
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
int c,n,Q;
namespace Treap{
	struct node{
		int l,r,siz,key;
		ll val,sum,add;
	} tri[3600005];
	int tot,root,idx;
	ll dat[N];
	int new_node(ll val){
		int p = ++ tot;
		tri[p].l = tri[p].r = 0;
		tri[p].siz = 1;
		tri[p].val = tri[p].sum = val;
		tri[p].key = rng();
		tri[p].add = 0;
		return p;
	}
	int cpy(int p){
		if(p == 0){
			return 0;
		}
		tot ++;
		tri[tot] = tri[p];
		return tot;
	}
	void pushdown(int p){
		if(tri[p].add != 0){
			if(tri[p].l != 0){
				tri[p].l = cpy(tri[p].l);
			}
			if(tri[p].r != 0){
				tri[p].r = cpy(tri[p].r);
			}
			ll t = tri[p].add;
			if(tri[p].l != 0){
				tri[tri[p].l].add = tri[tri[p].l].add + t;
				tri[tri[p].l].val = tri[tri[p].l].val + t;
				tri[tri[p].l].sum = tri[tri[p].l].sum + t * (ll)(tri[tri[p].l].siz);
			}
			if(tri[p].r != 0){
				tri[tri[p].r].add = tri[tri[p].r].add + t;
				tri[tri[p].r].val = tri[tri[p].r].val + t;
				tri[tri[p].r].sum = tri[tri[p].r].sum + t * (ll)(tri[tri[p].r].siz);
			}
			tri[p].add = 0;
		}
	}
	void dfs(int p){
		if(p == 0){
			return;
		}
		pushdown(p);
		dfs(tri[p].l);
		dat[++ dat[0]] = tri[p].val;
		dfs(tri[p].r);
	}
	void pushup(int p){
		tri[p].siz = tri[tri[p].l].siz + tri[tri[p].r].siz + 1;
		tri[p].sum = tri[tri[p].l].sum + tri[tri[p].r].sum + tri[p].val;
	}
	void split(int p,int k,int &x,int &y){
		if(p == 0){
			x = y = 0;
			return;
		}
		pushdown(p);
		if(tri[tri[p].l].siz >= k){
			y = cpy(p);
			split(tri[p].l,k,x,tri[y].l);
			pushup(y);
		}else{
			x = cpy(p);
			split(tri[p].r,k - tri[tri[p].l].siz - 1,tri[x].r,y);
			pushup(x);
		}
	}
	int merge(int x,int y){
		if(x == 0 or y == 0){
			return x + y;
		}
		if(tri[x].key < tri[y].key){
			pushdown(x);
			x = cpy(x);
			tri[x].r = merge(tri[x].r,y);
			pushup(x);
			return x;
		}else{
			pushdown(y);
			y = cpy(y);
			tri[y].l = merge(x,tri[y].l);
			pushup(y);
			return y;
		}
	}
	void add(int l,int r,ll val){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		y = cpy(y);
		tri[y].add = tri[y].add + val;
		tri[y].val = tri[y].val + val;
		tri[y].sum = tri[y].sum + val * (ll)(tri[y].siz);
		root = merge(merge(x,y),z);
	}
	ll query(int l,int r){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		ll res = tri[y].sum;
		root = merge(merge(x,y),z);
		return res;
	}
	void paste(int al,int ar,int bl,int br){
		int a,b,c,d;
		split(root,bl - 1,a,b);
		split(b,br - bl + 1,b,c);
		b = cpy(b);
		split(root,al - 1,a,c);
		split(c,ar - al + 1,c,d);
		root = merge(merge(a,b),d);
	}
	int build(int l,int r){
		if(l > r){
			return 0;
		}
		int mid = (l + r) >> 1;
		int p = new_node(dat[mid]);
		tri[p].l = build(l,mid - 1);
		tri[p].r = build(mid + 1,r);
		pushup(p);
		return p;
	}
}
int main(){
	srand(time(0));
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> c >> n >> Q;
	for(int i = 1;i <= n;i ++){
		cin >> Treap::dat[i];
	}
	Treap::root = Treap::build(1,n);
	while(Q --){
		int opt;
		cin >> opt;
		if(opt == 1){
			int l,r,val;
			cin >> l >> r >> val;
			Treap::add(l,r,val);
		}else if(opt == 2){
			int l1,r1,l2,r2;
			cin >> l1 >> r1 >> l2 >> r2;
			Treap::paste(l1,r1,l2,r2);
		}else{
			int l,r;
			cin >> l >> r;
			cout << Treap::query(l,r) << "\n";
		}
		if(Treap::tot > 2800000){
			Treap::dat[0] = 0;
			Treap::dfs(Treap::root);
			Treap::tot = Treap::root = 0;
			Treap::root = Treap::build(1,n);
		}
	}
	return 0;
}
```
