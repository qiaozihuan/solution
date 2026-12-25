这是一道~~可癌的毒瘤~~数据结构题。

### 前置知识

- [吉司机线段树](https://www.luogu.com.cn/article/yzzo6srn)

### 思路

首先，对于任何时刻任何 $i$ 都满足 $0 \le a_{i}$，为什么呢？最开始肯定是满足的，操作 $1$ 中的 $0 \le c$，操作 $2$ 又对 $0$ 取最大值，所以满足。

那么操作 $1$ 就是直接区间赋值，操作 $2$ 就是先加上 $c$，再和 $0$ 取最大值，操作 $3$ 因为对于任何时刻任何 $i$ 都满足 $0 \le a_{i}$，所以如果最小值大于 $0$，那么答案为 $0$，否则答案就为最小值的个数。

那么这道题就被我们转化成了吉司机线段树，结构体要维护什么呢？

```cpp
struct node{
	int l,r,cnt,cov;
	ll add,minn,se,tag;
} tri[N << 2];
```

`l` 和 `r` 表示区间范围，`minn` 和 `se` 表示最小值和严格次小值，`cnt` 表示最小值出现的次数，`add` 表示区间加标记，`cov` 表示区间赋值标记，`tag` 表示区间取最大标记。

这是上传：

```cpp
void pushup(int p){
	tri[p].minn = min(tri[p << 1].minn,tri[p << 1 | 1].minn);
	if(tri[p << 1].minn < tri[p << 1 | 1].minn){
		tri[p].se = min(tri[p << 1].se,tri[p << 1 | 1].minn);
		tri[p].cnt = tri[p << 1].cnt;
	}else if(tri[p << 1].minn > tri[p << 1 | 1].minn){
		tri[p].se = min(tri[p << 1].minn,tri[p << 1 | 1].se);
		tri[p].cnt = tri[p << 1 | 1].cnt;
	}else{
		tri[p].se = min(tri[p << 1].se,tri[p << 1 | 1].se);
		tri[p].cnt = tri[p << 1].cnt + tri[p << 1 | 1].cnt;
	}
}
```

这是对子节点下传不同的标记的函数：

```cpp
void apply_cov(int p,ll cov){
	tri[p].add = 0;
	tri[p].tag = LONG_LONG_MAX;
	tri[p].cnt = tri[p].r - tri[p].l + 1;
	tri[p].minn = tri[p].cov = cov;
	tri[p].se = LONG_LONG_MAX;
}
void apply_add(int p,ll add){
	tri[p].add += add;
	tri[p].minn += add;
	if(tri[p].se != LONG_LONG_MAX){
		tri[p].se += add;
	}
	if(tri[p].tag != LONG_LONG_MAX){
		tri[p].tag += add;
	}
}
void apply_max(int p,ll tag){
	if(tri[p].minn >= tag){
		return;
	}
	tri[p].minn = tag;
	tri[p].tag = tag;
}
```

这是下传懒标记的函数：

```cpp
void pushdown(int p){
	if(tri[p].cov != -1){
		apply_cov(p << 1,tri[p].cov);
		apply_cov(p << 1 | 1,tri[p].cov);
		tri[p].cov = -1;
	}
	if(tri[p].add != 0){
		apply_add(p << 1,tri[p].add);
		apply_add(p << 1 | 1,tri[p].add);
		tri[p].add = 0;
	}
	if(tri[p].tag != LONG_LONG_MAX){
		apply_max(p << 1,tri[p].tag);
		apply_max(p << 1 | 1,tri[p].tag);
		tri[p].tag = LONG_LONG_MAX;
	}
}
```

其他操作函数和普通线段树无异，只需要调用不同的操作函数（对子节点下传不同的标记的函数）即可，这里重点讲一下区间取最大值的函数，按照吉司机线段树的写法写：

```cpp
void update_max(int p,int l,int r){
	if(tri[p].l > r or tri[p].r < l or tri[p].minn > 0){
		return;
	}
	if(tri[p].l >= l and tri[p].r <= r and tri[p].se > 0){
		apply_max(p,0);
		return;
	}
	pushdown(p);
	update_max(p << 1,l,r);
	update_max(p << 1 | 1,l,r);
	pushup(p);
}
```

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define ll long long
#define N 300005
using namespace std;
int n,Q,dat[N];
namespace SegmentTree{
	struct node{
		int l,r,cnt,cov;
		ll add,minn,se,tag;
	} tri[N << 2];
	void pushup(int p){
		tri[p].minn = min(tri[p << 1].minn,tri[p << 1 | 1].minn);
		if(tri[p << 1].minn < tri[p << 1 | 1].minn){
			tri[p].se = min(tri[p << 1].se,tri[p << 1 | 1].minn);
			tri[p].cnt = tri[p << 1].cnt;
		}else if(tri[p << 1].minn > tri[p << 1 | 1].minn){
			tri[p].se = min(tri[p << 1].minn,tri[p << 1 | 1].se);
			tri[p].cnt = tri[p << 1 | 1].cnt;
		}else{
			tri[p].se = min(tri[p << 1].se,tri[p << 1 | 1].se);
			tri[p].cnt = tri[p << 1].cnt + tri[p << 1 | 1].cnt;
		}
	}
	void build(int p,int l,int r){
		tri[p].l = l,tri[p].r = r;
		tri[p].cov = -1;
		if(l == r){
			tri[p].minn = dat[l];
			tri[p].cnt = 1;
			tri[p].se = LONG_LONG_MAX;
			return;
		}
		int mid = (l + r) >> 1;
		build(p << 1,l,mid);
		build(p << 1 | 1,mid + 1,r);
		pushup(p);
	}
	void apply_cov(int p,ll cov){
		tri[p].add = 0;
		tri[p].tag = LONG_LONG_MAX;
		tri[p].cnt = tri[p].r - tri[p].l + 1;
		tri[p].minn = tri[p].cov = cov;
		tri[p].se = LONG_LONG_MAX;
	}
	void apply_add(int p,ll add){
		tri[p].add += add;
		tri[p].minn += add;
		if(tri[p].se != LONG_LONG_MAX){
			tri[p].se += add;
		}
		if(tri[p].tag != LONG_LONG_MAX){
			tri[p].tag += add;
		}
	}
	void apply_max(int p,ll tag){
		if(tri[p].minn >= tag){
			return;
		}
		tri[p].minn = tag;
		tri[p].tag = tag;
	}
	void pushdown(int p){
		if(tri[p].cov != -1){
			apply_cov(p << 1,tri[p].cov);
			apply_cov(p << 1 | 1,tri[p].cov);
			tri[p].cov = -1;
		}
		if(tri[p].add != 0){
			apply_add(p << 1,tri[p].add);
			apply_add(p << 1 | 1,tri[p].add);
			tri[p].add = 0;
		}
		if(tri[p].tag != LONG_LONG_MAX){
			apply_max(p << 1,tri[p].tag);
			apply_max(p << 1 | 1,tri[p].tag);
			tri[p].tag = LONG_LONG_MAX;
		}
	}
	void update(int p,int l,int r,ll val){
		if(tri[p].l >= l and tri[p].r <= r){
			apply_cov(p,val);
			return;
		}
		pushdown(p);
		int mid = (tri[p].l + tri[p].r) >> 1;
		if(l <= mid){
			update(p << 1,l,r,val);
		}
		if(r > mid){
			update(p << 1 | 1,l,r,val);
		}
		pushup(p);
	}
	void add(int p,int l,int r,ll val){
		if(tri[p].l >= l and tri[p].r <= r){
			apply_add(p,val);
			return;
		}
		pushdown(p);
		int mid = (tri[p].l + tri[p].r) >> 1;
		if(l <= mid){
			add(p << 1,l,r,val);
		}
		if(r > mid){
			add(p << 1 | 1,l,r,val);
		}
		pushup(p);
	}
	void update_max(int p,int l,int r){
		if(tri[p].l > r or tri[p].r < l or tri[p].minn > 0){
			return;
		}
		if(tri[p].l >= l and tri[p].r <= r and tri[p].se > 0){
			apply_max(p,0);
			return;
		}
		pushdown(p);
		update_max(p << 1,l,r);
		update_max(p << 1 | 1,l,r);
		pushup(p);
	}
	int query(int p,int l,int r){
		if(tri[p].l >= l and tri[p].r <= r){
			if(tri[p].minn == 0){
				return tri[p].cnt;
			}
			return 0;
		}
		pushdown(p);
		int mid = (tri[p].l + tri[p].r) >> 1,ans = 0;
		if(l <= mid){
			ans += query(p << 1,l,r);
		}
		if(r > mid){
			ans += query(p << 1 | 1,l,r);
		}
		return ans;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> Q;
	for(int i = 1;i <= n;i ++){
		cin >> dat[i];
	}
	SegmentTree::build(1,1,n);
	while(Q --){
		int opt,l,r,x;
		cin >> opt >> l >> r;
		if(opt == 1){
			cin >> x;
			SegmentTree::update(1,l,r,x);
		}else if(opt == 2){
			cin >> x;
			SegmentTree::add(1,l,r,x);
			SegmentTree::update_max(1,l,r);
		}else{
			cout << SegmentTree::query(1,l,r) << "\n";
		}
	}
	return 0;
}
```
