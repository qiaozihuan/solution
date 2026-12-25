> 希望大家不要像我一样，觉得「单点修改+区间染色」不构成颜色端均摊。

感觉正着扫做操作 $1$、$2$ 可能是个天坑，于是考虑倒着做扫描线，也就是固定左端点，自由右端点。

考虑一个操作 $3$ 在前面被一个操作 $2$ 覆盖了，则左边面的所有操作对当前操作来说都无效了，也就是每个操作 $3$ 只会被覆盖一次。

再考虑操作 $1$ 对操作 $3$ 的影响，发现如果操作 $3$ 已经被操作 $2$ 覆盖了，则此时的操作 $1$ 是无用的；如果没被覆盖，则说明在未来我们的 $x,y$ 的意义是反着的，此时若有操作 $2$ 覆盖了 $y$ 等于在操作 $1$ 后面覆盖了 $x$，这一个性质启发了我们遇到操作 $1$ 时应该直接交换，这样才不影响正确性。

然后站在操作 $2$ 的角度上观察，发现有可能一次操作 $2$ 会在同一个位置覆盖掉多个操作 $3$，这启发我们用 `vector` 维护每个位置的操作 $3$。

更加深入的，发现交换操作等价于「两次单点染色」，发现我们待覆盖的区域和一次覆盖的区域可以颜色端均摊，用 ODT 维护这个颜色端均摊就好。

综上，不难得出扫描线左移是我们需要干什么：

1. 遇到操作 $1$ 时：直接交换两个位置的 `vector`，ODT 上交换两个位置的颜色。
2. 遇到操作 $2$ 时：ODT 上区间染色 $1$，然后对每一个颜色为 $0$ 的位置依次处理完询问，并清空 `vector`。
3. 遇到操作 $3$ 时：ODT 单点染色 $0$，然后将当前操作编号压入对应位置的 `vector` 中。

每次查询的时候就是一个区间和，直接树状数组维护就好，时间复杂度 $O((m+q)\log n)$。

由于这个做法有点过于笨拙，所以可能需要卡卡常。

```cpp
int n, m, q;
struct Operation{
	int tp;
	int c;
	int l, r;
} opts[MAX_SIZE];

struct node{
	int l, r;
	mutable int col;
	inline bool operator < (const node &oth) const {
		return l < oth.l;
	}
};

int bit[MAX_SIZE];
void add(int pos, int val) {
	while(pos <= m) {
		bit[pos] += val;
		pos += lowbit(pos);
	}
}

int ask(int pos) {
	int ans = 0;
	while(pos > 0) {
		ans += bit[pos];
		pos -= lowbit(pos);
	}
	return ans;
}

int ask(int l, int r) {
	return ask(r) - ask(l - 1);
}

vector<int> container[MAX_SIZE];

set<node> tree;
auto split(int pos) {
	if(pos == n + 1)
		return tree.end();
	auto it = tree.lower_bound({pos, 0, 0});
	if(it->l == pos)
		return it;
	--it;
	int l = it->l;
	int r = it->r;
	int c = it->col;
	tree.erase(it);
	tree.insert({l, pos - 1, c});
	return tree.insert({pos, r, c}).first;
}

void assign(int l, int r, int x) {
	auto itr = split(r + 1);
	auto itl = split(l);
	for(auto it = itl; it != itr; ++it) {
		if(it->col) {
			debugf("[%lld, %lld] is need to be set\n", it->l, it->r);
			for(auto e : container[it->l]) {
				add(e, x);
			}
			container[it->l].clear();
		}
	}
	tree.erase(itl, itr);
	tree.insert({l, r, 0});
}

void draw(int l, int r, int c) {
	debugf("[%lld, %lld] <- %lld\n",l,r,c);
	auto itr = split(r + 1);
	auto itl = split(l);
	tree.erase(itl, itr);
	tree.insert({l, r, c});
}

void swp(int x, int y) {
	auto it1 = tree.lower_bound({x, 0, 0});
	if(it1->l != x || it1 == tree.end())
		--it1;
	int colx = it1->col;
	auto it2 = tree.lower_bound({y, 0, 0});
	if(it2->l != y || it2 == tree.end())
		--it2;
	int coly = it2->col;
	if(colx!=coly){
		debugf("Swapped %lld and %lld\n",x,y);
		draw(y,y,colx);
		draw(x,x,coly);
	}
	container[x].swap(container[y]);
}

struct Query{
	int l, r, id;
	bool operator < (const Query &oth) {
		return l > oth.l;
	}
};
Query qwq[MAX_SIZE];
int ans[MAX_SIZE];

void solve() {
	read(n, m, q);
	fore(i, 1, m) {
		opts[i].tp = read();
		switch (opts[i].tp) {
		case 1:
			opts[i].l = read();
			opts[i].r = read();
			break;
		case 2:
			opts[i].l = read();
			opts[i].r = read();
			opts[i].c = read();
			break;
		case 3:
			opts[i].c = read();
			break;
		default:
			assert(1!=1);
			break;
		}
	}
	debugf("------------------------------\n");
	tree.insert({1, n, 0});
	fore(i, 1, q) {
		qwq[i].l = read();
		qwq[i].r = read();
		qwq[i].id = i;
	}
	sort(qwq + 1, qwq + q + 1);
	int p = 1;
	backward(i, 1, m) {
		switch(opts[i].tp) {
		case 1:
			swp(opts[i].l, opts[i].r);
			break;
		case 2:
			assign(opts[i].l, opts[i].r, opts[i].c);
			break;
		case 3:
			draw(opts[i].c, opts[i].c, 1);
			container[opts[i].c].push_back(i);
			break;
		}
		while(qwq[p].l == i) {
			ans[qwq[p].id] = ask(qwq[p].l, qwq[p].r);
			++p;
		}
	}
	fore(i, 1, q){
		write(ans[i], '\n');
	}
}
```
