这是一道~~可癌的毒瘤~~题。

### 前置知识

- [Treap](https://oi.wiki/ds/treap/)

### 思路

考虑在每个节点使用 $tag$ 表示区间赋值的标记，$fir$ 表示区间加等差数列的首项，$com$ 表示公差，我们思考如何讲一个区间打上标记：

- 区间赋值操作（将区间赋值为 $x$）：讲 $fir$ 和 $com$ 全部清空，当前节点的 $val$ 赋值为 $x$，$sum$ 赋值为 $x$ 乘以节点数量，$tag$ 赋值为 $x$，代码如下：

```cpp
void apply_tag(int p,ll tag){
	tri[p].tag = tag;
	tri[p].val = tag;
	tri[p].sum = tag * (ll)(tri[p].siz);
	tri[p].fir = tri[p].com = 0;
}
```

- 区间加上一个等差数列的操作（首项为 $x$，公差为 $y$，设当前节点的大小为 $siz$），将 $fir$ 和 $com$ 分别加上 $x$ 和 $y$，因为等差数列可以直接将首项和公差直接相加，然后将 $sum$ 加上 $(2 \times fir + com \times (siz - 1)) \times siz \div 2$ 即等差数列求和公式：首项加模型乘以项数除以二，当前节点的 $val$ 加上左儿子的大小乘以 $com$ 加上 $fir$，代码：

```cpp
void apply_com(int p,ll fir,ll com){
	tri[p].com += com;
	tri[p].fir += fir;
	tri[p].val += (ll)(tri[tri[p].l].siz) * com + fir;
	tri[p].sum += (fir + fir + com * (ll)(tri[p].siz - 1)) * (ll)(tri[p].siz) / 2;
}
```

那么我们的每个节点就需要存储如下信息：

```cpp
struct node{
	int l,r,siz,rnd;
	ll sum,val,tag,fir,com;
};
```

分别表示左儿子、右儿子、大小、随机数、答案、当前点的值、区间赋值标记、等差序列首项标记、等差序列公差标记。

那么我们的 `pushdown` 函数就应该先下降区间赋值标记，再下降区间加上等差数列的标记：

```cpp
void pushdown(int p){
	if(tri[p].tag != 0){
		if(tri[p].l != 0){
			apply_tag(tri[p].l,tri[p].tag);
		}
		if(tri[p].r != 0){
			apply_tag(tri[p].r,tri[p].tag);
		}
		tri[p].tag = 0;
	}
	if(tri[p].com != 0){
		if(tri[p].l != 0){
			apply_com(tri[p].l,tri[p].fir,tri[p].com);
		}
		if(tri[p].r != 0){
			apply_com(tri[p].r,tri[p].fir + (ll)(tri[tri[p].l].siz + 1) * tri[p].com,tri[p].com);
		}
		tri[p].fir = tri[p].com = 0;
	}
}
```

其他部分就跟普通平衡树是差不多的了。

### Code

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 100005
using namespace std;
int n,Q,dat[N];
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
namespace Treap{
	struct node{
		int l,r,siz,rnd;
		ll sum,val,tag,fir,com;
	} tri[N << 1];
	int tot,root;
	int new_node(ll val){
		tri[++ tot].val = val;
		tri[tot].sum = val;
		tri[tot].siz = 1;
		tri[tot].rnd = rng();
		return tot;
	}
	void pushup(int p){
		tri[p].siz = tri[tri[p].l].siz + tri[tri[p].r].siz + 1;
		tri[p].sum = tri[tri[p].l].sum + tri[tri[p].r].sum + tri[p].val;
	}
	void apply_tag(int p,ll tag){
		tri[p].tag = tag;
		tri[p].val = tag;
		tri[p].sum = tag * (ll)(tri[p].siz);
		tri[p].fir = tri[p].com = 0;
	}
	void apply_com(int p,ll fir,ll com){
		tri[p].com += com;
		tri[p].fir += fir;
		tri[p].val += (ll)(tri[tri[p].l].siz) * com + fir;
		tri[p].sum += (fir + fir + com * (ll)(tri[p].siz - 1)) * (ll)(tri[p].siz) / 2;
	}
	void pushdown(int p){
		if(tri[p].tag != 0){
			if(tri[p].l != 0){
				apply_tag(tri[p].l,tri[p].tag);
			}
			if(tri[p].r != 0){
				apply_tag(tri[p].r,tri[p].tag);
			}
			tri[p].tag = 0;
		}
		if(tri[p].com != 0){
			if(tri[p].l != 0){
				apply_com(tri[p].l,tri[p].fir,tri[p].com);
			}
			if(tri[p].r != 0){
				apply_com(tri[p].r,tri[p].fir + (ll)(tri[tri[p].l].siz + 1) * tri[p].com,tri[p].com);
			}
			tri[p].fir = tri[p].com = 0;
		}
	}
	void split(int p,int k,int &x,int &y){
		if(p == 0){
			x = y = 0;
			return;
		}
		pushdown(p);
		if(tri[tri[p].l].siz >= k){
			y = p;
			split(tri[p].l,k,x,tri[p].l);
			pushup(p);
		}else{
			x = p;
			split(tri[p].r,k - tri[tri[p].l].siz - 1,tri[p].r,y);
			pushup(p);
		}
	}
	int merge(int x,int y){
		if(x == 0 or y == 0){
			return x + y;
		}
		if(tri[x].rnd < tri[y].rnd){
			pushdown(x);
			tri[x].r = merge(tri[x].r,y);
			pushup(x);
			return x;
		}else{
			pushdown(y);
			tri[y].l = merge(x,tri[y].l);
			pushup(y);
			return y;
		}
	}
	void add(int x){
		root = merge(root,new_node(x));
	}
	void update(int l,int r,ll x){
		int a,b,c;
		split(root,l - 1,a,b);
		split(b,r - l + 1,b,c);
		apply_tag(b,x);
		root = merge(merge(a,b),c);
	}
	void update(int l,int r,ll fir,ll com){
		int a,b,c;
		split(root,l - 1,a,b);
		split(b,r - l + 1,b,c);
		apply_com(b,fir,com);
		root = merge(merge(a,b),c);
	}
	void insert(int pos,ll x){
		int a,b;
		split(root,pos - 1,a,b);
		root = merge(merge(a,new_node(x)),b);
	}
	ll query(int l,int r){
		int a,b,c;
		split(root,l - 1,a,b);
		split(b,r - l + 1,b,c);
		ll res = tri[b].sum;
		root = merge(merge(a,b),c);
		return res;
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> Q;
	for(int i = 1;i <= n;i ++){
		cin >> dat[i];
		Treap::add(dat[i]);
	}
	while(Q --){
		int opt;
		cin >> opt;
		if(opt == 1){
			int l,r;
			ll x;
			cin >> l >> r >> x;
			Treap::update(l,r,x);
		}else if(opt == 2){
			int l,r;
			ll x;
			cin >> l >> r >> x;
			Treap::update(l,r,x,x);
		}else if(opt == 3){
			int pos;
			ll x;
			cin >> pos >> x;
			Treap::insert(pos,x);
		}else{
			int l,r;
			cin >> l >> r;
			cout << Treap::query(l,r) << "\n";
		}
	}
	return 0;
}
```
