这是一道~~可癌的毒瘤~~题。

### 前置知识

- [FHQ-Treap](https://oi.wiki/ds/treap/)

### 思路

这是一道 FHQ-Treap 板子题，操作 $1$、$2$、$3$、$6$ 都是模板，操作 $4$、$5$ 可以把数列分成 $[1,l_{1} - 1]$、$[l_{1},r_{1}]$、$[r_{1} + 1,l_{2} - 1]$、$[l_{2},r_{2}]$、$[r_{2} + 1,n]$（假设 $l_{1} \leq r_{1} < l_{2} \leq r_{2}$），然后操作 $4$ 直接把 $[l_{1},r_{1}]$ 复制到 $[l_{2},r_{2}]$，操作 $5$ 就直接交换 $[l_{1},r_{1}]$ 和 $[l_{2},r_{2}]$，在 `merge` 和 `split` 函数中要新建节点，每次操作结束后如果节点数量超过了阈值就要线性重构一下。

### Code

细节很多，希望代码可以帮助理解。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 3e5 + 10,mod = 1e9 + 7;
int n,Q,lst;
namespace Treap{
	struct node{
		int l,r,siz,val,sum,key,add,tag;
		bool rev;
	} tri[3600005];
	int tot,root,idx,dat[N];
	int new_node(int val){
		int p = ++tot;
		tri[p].l = tri[p].r = 0;
		tri[p].siz = 1;
		tri[p].val = tri[p].sum = val;
		tri[p].key = rand();
		tri[p].add = 0;
		tri[p].tag = -1;
		tri[p].rev = false;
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
		if(tri[p].tag != -1 or tri[p].add != 0 or tri[p].rev == true){
			if(tri[p].l != 0){
				tri[p].l = cpy(tri[p].l);
			}
			if(tri[p].r != 0){
				tri[p].r = cpy(tri[p].r);
			}
		}
		if(tri[p].tag != -1){
			int t = tri[p].tag;
			if(tri[p].l != 0){
				tri[tri[p].l].tag = t;
				tri[tri[p].l].val = t;
				tri[tri[p].l].sum = (1ll * t * tri[tri[p].l].siz) % mod;
				tri[tri[p].l].add = 0;
			}
			if(tri[p].r != 0){
				tri[tri[p].r].tag = t;
				tri[tri[p].r].val = t;
				tri[tri[p].r].sum = (1ll * t * tri[tri[p].r].siz) % mod;
				tri[tri[p].r].add = 0;
			}
			tri[p].tag = -1;
		}
		if(tri[p].add != 0){
			int t = tri[p].add;
			if(tri[p].l != 0){
				tri[tri[p].l].add = (tri[tri[p].l].add + t) % mod;
				tri[tri[p].l].val = (tri[tri[p].l].val + t) % mod;
				tri[tri[p].l].sum = (tri[tri[p].l].sum + 1ll * t * tri[tri[p].l].siz % mod) % mod;
			}
			if(tri[p].r != 0){
				tri[tri[p].r].add = (tri[tri[p].r].add + t) % mod;
				tri[tri[p].r].val = (tri[tri[p].r].val + t) % mod;
				tri[tri[p].r].sum = (tri[tri[p].r].sum + 1ll * t * tri[tri[p].r].siz % mod) % mod;
			}
			tri[p].add = 0;
		}
		if(tri[p].rev == true){
			swap(tri[p].l,tri[p].r);
			if(tri[p].l != 0){
				tri[tri[p].l].rev ^= 1;
			}
			if(tri[p].r != 0){
				tri[tri[p].r].rev ^= 1;
			}
			tri[p].rev = false;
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
		tri[p].sum = ((tri[tri[p].l].sum + tri[tri[p].r].sum) % mod + tri[p].val) % mod;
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
	void add(int l,int r,int val){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		y = cpy(y);
		tri[y].add = (tri[y].add + val) % mod;
		tri[y].val = (tri[y].val + val) % mod;
		tri[y].sum = (tri[y].sum + 1ll * val * tri[y].siz % mod) % mod;
		root = merge(merge(x,y),z);
	}
	void update(int l,int r,int val){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		y = cpy(y);
		tri[y].tag = val;
		tri[y].val = val;
		tri[y].sum = (1ll * val * tri[y].siz) % mod;
		tri[y].add = 0;
		root = merge(merge(x,y),z);
	}
	void reverse(int l,int r){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		y = cpy(y);
		tri[y].rev ^= 1;
		root = merge(merge(x,y),z);
	}
	int query(int l,int r){
		int x,y,z;
		split(root,l - 1,x,y);
		split(y,r - l + 1,y,z);
		int res = tri[y].sum;
		root = merge(merge(x,y),z);
		return res;
	}
	void paste(int al,int ar,int bl,int br){
		bool flag = false;
		if(al > bl){
			swap(al,bl);
			swap(ar,br);
			flag = true;
		}
		int x,y,z,t,k;
		split(root,al - 1,x,y);
		split(y,ar - al + 1,y,z);
		split(z,bl - ar - 1,z,t);
		split(t,br - bl + 1,t,k);
		if(flag == false){
			t = cpy(y);
			root = merge(merge(merge(merge(x,y),z),t),k);
		}else{
			y = cpy(t);
			root = merge(merge(merge(merge(x,y),z),t),k);
		}
	}
	void swp(int al,int ar,int bl,int br){
		if(al > bl){
			swap(al,bl);
			swap(ar,br);
		}
		int x,y,z,t,k;
		split(root,al - 1,x,y);
		split(y,ar - al + 1,y,z);
		split(z,bl - ar - 1,z,t);
		split(t,br - bl + 1,t,k);
		root = merge(merge(merge(merge(x,t),z),y),k);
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
	cin >> n >> Q;
	for(int i = 1;i <= n;i ++){
		cin >> Treap::dat[i];
	}
	Treap::root = Treap::build(1,n);
	while(Q --){
		int opt;
		cin >> opt;
		if(opt == 1){
			int l,r;
			cin >> l >> r;
			l ^= lst,r ^= lst;
			lst = Treap::query(l,r);
			cout << lst << '\n';
		}else if(opt == 2){
			int l,r,val;
			cin >> l >> r >> val;
			l ^= lst,r ^= lst,val ^= lst;
			Treap::update(l,r,val);
		}else if(opt == 3){
			int l,r,val;
			cin >> l >> r >> val;
			l ^= lst,r ^= lst,val ^= lst;
			Treap::add(l,r,val);
		}else if(opt == 4){
			int al,ar,bl,br;
			cin >> al >> ar >> bl >> br;
			al ^= lst,ar ^= lst,bl ^= lst,br ^= lst;
			Treap::paste(al,ar,bl,br);
		}else if(opt == 5){
			int al,ar,bl,br;
			cin >> al >> ar >> bl >> br;
			al ^= lst,ar ^= lst,bl ^= lst,br ^= lst;
			Treap::swp(al,ar,bl,br);
		}else{
			int l,r;
			cin >> l >> r;
			l ^= lst,r ^= lst;
			Treap::reverse(l,r);
		}
		if(Treap::tot > 2800000){
			Treap::dat[0] = 0;
			Treap::dfs(Treap::root);
			Treap::tot = Treap::root = 0;
			Treap::root = Treap::build(1,n);
		}
	}
	Treap::dat[0] = 0;
	Treap::dfs(Treap::root);
	for(int i = 1;i <= n;i ++){
		cout << Treap::dat[i] << ' ';
	}
	return 0;
}
```
