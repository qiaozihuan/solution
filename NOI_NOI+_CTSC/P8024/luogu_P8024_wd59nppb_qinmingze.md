[题目传送门](https://www.luogu.com.cn/problem/P8024)

### 思路

看完本题，不难想到本题考察的是线段树。

#### 1. 变量

对于本题，我们需要存储一下变量：

- ``l`` 代表当前线段的左端点。

- ``r`` 代表当前线段的右端点。

- ``tmax`` 代表当前区间的最大值。

- ``mintag`` 代表对第二个操作中取 $\min$ 操作的懒标记，一开始将其赋值为**最大值**。

- ``maxtag`` 代表对第三个操作中取 $\max$ 操作的懒标记，一开始将其赋值为**最小值**。

- ``tag`` 代表对区间加和的懒标记，开始时，将其赋值为 $0$。

虽然这样存储的变量会很多，但却帮助了我们在接下来的处理中让我们方便了很多。

#### 2. 建树

```cpp
void build(int i, int l, int r){
	tree[i].l = l; tree[i].r = r; tree[i].maxtag = -2e9; tree[i].mintag = 2e9;//同上，将 maxtag 的值赋为最小值，将 mintag 的值赋为最大值。
	if(l == r){
		tree[i].tmax = a[l];
		return ;
	}
	int mid = l + r >> 1;
	build(i << 1, l, mid); build(i << 1 | 1, mid + 1, r);
	pushup(i);
}
```
建树的过程中，我们只需要注意按上述维护的变量信息，对 ``maxtag`` 和 ``mintag`` 两个变量进行特殊的赋值即可。

最下面的 ``pushup`` 部分我们只需要按照常规操作，将每个区间的最大值都进行维护就可以了。

```cpp
void pushup(int i){
	tree[i].tmax = max(tree[i << 1].tmax, tree[i << 1 | 1].tmax);
}
```

#### 3. 区间加

对于区间加的操作，我们在增加的操作时，需要注意在更改区间内的时候，不仅要对 ``tag`` 和 ``tmax`` 进行更改，更要注意在执行这个操作的时候，如果此时 ``maxtag`` 或者 ``mintag`` 有值的话，那我们需要对 ``maxtag`` 和 `` mintag`` 的值**进行更改**，因为此时的砍伐和种树两个操作如果正常的话应该是**已经执行**完了的。相同的，在 ``pushdown`` 的时候，也需要按照上述操作对下面的子区间进行**相同的操作**。

```cpp
void add(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){//在范围内。
		tree[i].tmax += k;//最大值更新。
		tree[i].tag += k;//更新区间加和懒标记 tag。
		if(tree[i].maxtag != -2e9) tree[i].maxtag += k;//更新区间最大值操作懒标记 maxtag。
		if(tree[i].mintag != 2e9) tree[i].mintag += k;//更新区间最小值操作懒标记 mintag。
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) add(i << 1, l, r, k);
	if(r >= mid + 1) add(i << 1 | 1, l, r, k);
	pushup(i);
}
```

#### 4. 区间取最小值

对于第二个操作，我们仿照区间和的思路，不光对 ``tmax`` 取 $\min$，同时也对 ``mintag`` 和 ``maxtag`` 取 $\min$，同样，``pushdown`` 部分类似。

- 对 ``mintag`` 取 $\min$ 是因为如果我们当前的 ``h`` 是要大于当前的 ``mintag`` 的话，那么当前操作便**不会对树的高度产生任何影响**，因此这次操作是没有用的。

- 对于 ``maxtag`` 取 $\min$ 则是因为我们需要对刚刚种的树也执行操作，才能保证结果无误。

```cpp
void change(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){//在区间内
		tree[i].tmax = min(tree[i].tmax, k);//更新当前区间的信息。
		tree[i].maxtag = min(tree[i].maxtag, k);
		tree[i].mintag = min(tree[i].mintag, k);
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) change(i << 1, l, r, k);
	if(r >= mid + 1) change(i << 1 | 1, l, r, k);
	pushup(i);
}
```

#### 5. 区间取最大值

对于第三个操作，处理方式和第二个操作基本相同，可以看成是第二个操作的相反操作，在这里不再过多的赘述。

```cpp
void update(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){//在区间内。
		tree[i].tmax = max(tree[i].tmax, k);//对当前区间内的信息进行更新。
		tree[i].maxtag = max(tree[i].maxtag, k);
		tree[i].mintag = max(tree[i].mintag, k);
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) update(i << 1, l, r, k);
	if(r >= mid + 1) update(i << 1 | 1, l, r, k);
	pushup(i);
}
```

#### 6. 区间查询最大值

这是一个常规操作，代码如下：

```cpp
int findmax(int i, int l, int r){
	if(tree[i].l >= l && tree[i].r <= r) return tree[i].tmax;//在区间内直接返回。
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1, ans = -2e9;
	if(l <= mid) ans = max(ans, findmax(i << 1, l, r));//左子区间内有。
	if(r >= mid + 1) ans = max(ans, findmax(i << 1 | 1, l, r));//右子区间内右。
	return ans;
	pushup(i);
}
```

#### 7. 向下传递标记

仿照上述的三个操作，对下面的子区间进行更改。

```cpp
void pushdown(int i){
	if(tree[i].tag){//区间加下传标记。
		tree[i << 1].tmax += tree[i].tag;
		tree[i << 1 | 1].tmax += tree[i].tag;
		tree[i << 1].tag += tree[i].tag;
		tree[i << 1 | 1].tag += tree[i].tag;
		if(tree[i << 1].maxtag != -2e9) tree[i << 1].maxtag += tree[i].tag;
		if(tree[i << 1].mintag != 2e9) tree[i << 1].mintag += tree[i].tag;
		if(tree[i << 1 | 1].maxtag != -2e9) tree[i << 1 | 1].maxtag += tree[i].tag;
		if(tree[i << 1 | 1].mintag != 2e9) tree[i << 1 | 1].mintag += tree[i].tag;
		tree[i].tag = 0;
	}
	if(tree[i].mintag != 2e9){//区间取最小值下传标记。
		tree[i << 1].mintag = min(tree[i << 1].mintag, tree[i].mintag);
		tree[i << 1 | 1].mintag = min(tree[i << 1 | 1].mintag, tree[i].mintag);
		tree[i << 1].maxtag = min(tree[i << 1].maxtag, tree[i].mintag);
		tree[i << 1 | 1].maxtag = min(tree[i << 1 | 1].maxtag, tree[i].mintag);
		tree[i << 1].tmax = min(tree[i << 1].tmax, tree[i].mintag);
		tree[i << 1 | 1].tmax = min(tree[i << 1 | 1].tmax, tree[i].mintag);
		tree[i].mintag = 2e9;
	}
	if(tree[i].maxtag != -2e9){//区间取最大值下传标记。
		tree[i << 1].maxtag = max(tree[i << 1].maxtag, tree[i].maxtag);
		tree[i << 1 | 1].maxtag = max(tree[i << 1 | 1].maxtag, tree[i].maxtag);
		tree[i << 1].mintag = max(tree[i << 1].mintag, tree[i].maxtag);
		tree[i << 1 | 1].mintag = max(tree[i << 1 | 1].mintag, tree[i].maxtag);
		tree[i << 1].tmax = max(tree[i << 1].tmax, tree[i].maxtag);
		tree[i << 1 | 1].tmax = max(tree[i << 1 | 1].tmax, tree[i].maxtag);
		tree[i].maxtag = -2e9;
	}
}
```
### 代码

```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 5e5 + 10;

int a[N];

struct node{
	int l, r, tmax, tag, maxtag, mintag;
}tree[N * 4];

void pushup(int i){
	tree[i].tmax = max(tree[i << 1].tmax, tree[i << 1 | 1].tmax);
}

void build(int i, int l, int r){
	tree[i].l = l; tree[i].r = r; tree[i].maxtag = -2e9; tree[i].mintag = 2e9;
	if(l == r){
		tree[i].tmax = a[l];
		return ;
	}
	int mid = l + r >> 1;
	build(i << 1, l, mid); build(i << 1 | 1, mid + 1, r);
	pushup(i);
}

void pushdown(int i){
	if(tree[i].tag){
		tree[i << 1].tmax += tree[i].tag;
		tree[i << 1 | 1].tmax += tree[i].tag;
		tree[i << 1].tag += tree[i].tag;
		tree[i << 1 | 1].tag += tree[i].tag;
		if(tree[i << 1].maxtag != -2e9) tree[i << 1].maxtag += tree[i].tag;
		if(tree[i << 1].mintag != 2e9) tree[i << 1].mintag += tree[i].tag;
		if(tree[i << 1 | 1].maxtag != -2e9) tree[i << 1 | 1].maxtag += tree[i].tag;
		if(tree[i << 1 | 1].mintag != 2e9) tree[i << 1 | 1].mintag += tree[i].tag;
		tree[i].tag = 0;
	}
	if(tree[i].mintag != 2e9){
		tree[i << 1].mintag = min(tree[i << 1].mintag, tree[i].mintag);
		tree[i << 1 | 1].mintag = min(tree[i << 1 | 1].mintag, tree[i].mintag);
		tree[i << 1].maxtag = min(tree[i << 1].maxtag, tree[i].mintag);
		tree[i << 1 | 1].maxtag = min(tree[i << 1 | 1].maxtag, tree[i].mintag);
		tree[i << 1].tmax = min(tree[i << 1].tmax, tree[i].mintag);
		tree[i << 1 | 1].tmax = min(tree[i << 1 | 1].tmax, tree[i].mintag);
		tree[i].mintag = 2e9;
	}
	if(tree[i].maxtag != -2e9){
		tree[i << 1].maxtag = max(tree[i << 1].maxtag, tree[i].maxtag);
		tree[i << 1 | 1].maxtag = max(tree[i << 1 | 1].maxtag, tree[i].maxtag);
		tree[i << 1].mintag = max(tree[i << 1].mintag, tree[i].maxtag);
		tree[i << 1 | 1].mintag = max(tree[i << 1 | 1].mintag, tree[i].maxtag);
		tree[i << 1].tmax = max(tree[i << 1].tmax, tree[i].maxtag);
		tree[i << 1 | 1].tmax = max(tree[i << 1 | 1].tmax, tree[i].maxtag);
		tree[i].maxtag = -2e9;
	}
}

void add(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){
		tree[i].tmax += k;
		tree[i].tag += k;
		if(tree[i].maxtag != -2e9) tree[i].maxtag += k;
		if(tree[i].mintag != 2e9) tree[i].mintag += k;
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) add(i << 1, l, r, k);
	if(r >= mid + 1) add(i << 1 | 1, l, r, k);
	pushup(i);
}

void change(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){
		tree[i].tmax = min(tree[i].tmax, k);
		tree[i].maxtag = min(tree[i].maxtag, k);
		tree[i].mintag = min(tree[i].mintag, k);
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) change(i << 1, l, r, k);
	if(r >= mid + 1) change(i << 1 | 1, l, r, k);
	pushup(i);
}

void update(int i, int l, int r, int k){
	if(tree[i].l >= l && tree[i].r <= r){
		tree[i].tmax = max(tree[i].tmax, k);
		tree[i].maxtag = max(tree[i].maxtag, k);
		tree[i].mintag = max(tree[i].mintag, k);
		return ;
	}
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1;
	if(l <= mid) update(i << 1, l, r, k);
	if(r >= mid + 1) update(i << 1 | 1, l, r, k);
	pushup(i);
}

int findmax(int i, int l, int r){
	if(tree[i].l >= l && tree[i].r <= r) return tree[i].tmax;
	pushdown(i);
	int mid = tree[i].l + tree[i].r >> 1, ans = -2e9;
	if(l <= mid) ans = max(ans, findmax(i << 1, l, r));
	if(r >= mid + 1) ans = max(ans, findmax(i << 1 | 1, l, r));
	return ans;
	pushup(i);
}

int main(){
	int n, q;
	cin >> n >> q;
	for(int i = 1; i <= n; i++) cin >> a[i];
	build(1, 1, n);
	while(q--){
		int op, x, y, z;
		cin >> op >> x >> y;
		if(op == 1){
			cin >> z;
			add(1, x, y, z);
		}else if(op == 2){
			cin >> z;
			change(1, x, y, z);
		}else if(op == 3){
			cin >> z;
			update(1, x, y, z);
		}else {
			cout << findmax(1, x, y) << endl;
		}
	}
}
```
