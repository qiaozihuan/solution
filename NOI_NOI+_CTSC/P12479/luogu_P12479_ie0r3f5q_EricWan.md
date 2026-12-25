贪心，看不懂；并查集，没学过。

我会 DP！

定义 $f_i(j)$ 表示钦定中位数为 $j$ 时 $i$ 子树内的一个包含 $i$ 的连通块的 $cnt\times j-sum$ 的最大值，若此值为负则 $f_i(j)$ 为 $0$。形象地理解就是 $i$ 子树可以为他的爹分担的一些代价。

状态定义好了，考虑转移。无法像普通 DP 一样写出转移方程，但是容易观察到 $f_i$ 为分段一次函数组成的凸包而且每一个一次函数的斜率为非正整数。$f_i$ 由它的儿子的凸包点加再点加上 $y=w_i-x$ 后将小于 $0$ 的部分拍成 $0$ 形成。

如果脑子转不过来，就自己画画图，我们维护的是一个单调递减的，最终会在一个位置变成 $0$ 的函数，定义域是非负实数，下凸。

我们 slope trick 一下，维护凸包的顶点的横坐标和斜率变化量，因为每一个儿子凸包都是一个在正无穷处为 $0$ 的函数，我们把儿子的信息合并即可。定义 $LIM$ 为一个充分大的数，$2\times10^9$ 够用，我们将这个函数的 $[0,LIM+w_i]$ 这一段加上 $y=LIM+w_i-x$，也就是在 $LIM+w_i$ 处加一个斜率变化量为 $1$ 的顶点（这个顶点是在 $x$ 轴上的，很巧妙地使得后面方便处理）。然后找到函数上纵坐标为 $LIM$ 的横坐标，合并这个横坐标到正无穷的所有顶点的斜率总变化量，并让这些变化挂在这个横坐标上，就实现了将小于 $0$ 的部分拍成 $0$。

对于一个点 $i$，它的答案就是 $f_i(j)=0$ 的最小的 $j$，换句话说就是横坐标最大的顶点。

于是，我们使用可并堆（大顶）维护 slope trick，`__gnu_pbds::priority_queue<pair<float, int> >`。时间复杂度均摊下来是 $O(n\log n)$，大常数但是非常跑不满，差一点就能最优解了。

真的是非常好想非常好写非常快。手写可并堆加快读可以冲刺到最优解。

:::success[代码]
前面都是板子，从 309 行开始阅读体验最佳。
```cpp
// Problem: P12479 [集训队互测 2024] 长野原龙势流星群
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P12479
// Memory Limit: 512 MB
// Time Limit: 1000 ms
// 
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
using namespace std;
namespace fast_ios {
	#define fast_ios_buffer_enough
	// #define fast_is_buffer_enough
	// #define fast_os_buffer_enough
	// #define fast_ios_jump_invisible
	// #define fast_is_jump_invisible
	// #define fast_os_jump_invisible
	#ifdef fast_ios_buffer_enough
		#define fast_is_buffer_enough
		#define fast_os_buffer_enough
	#endif
	#ifdef fast_ios_jump_invisible
		#define fast_is_jump_invisible
		#define fast_os_jump_invisible
	#endif
	template<size_t buffer_size = 65536>
	struct fast_reader_t {
		// short, int, long, long long, __int128
		// unsigned short, int, long, long long, __int128
	    // very safe if there are no overflow
		size_t cursor;
		unsigned char c;
		unsigned char buffer[buffer_size];
		inline fast_reader_t() : cursor(buffer_size), c(EOF) {
			for (size_t i = fread(buffer, 1, buffer_size, stdin); i < buffer_size; i++) {
				buffer[i] = EOF;
			}
			cursor = 0;
		}
		inline unsigned char &get() {
			#ifndef fast_is_buffer_enough
			if (cursor < buffer_size) {
			#endif
				return c = buffer[cursor++];
			#ifndef fast_is_buffer_enough
			}
			for (size_t i = fread(buffer, 1, buffer_size, stdin); i < buffer_size; i++) {
				buffer[i] = EOF;
			}
			return c = buffer[(cursor = 0)++];
			#endif
		}
		inline void unget() {
			cursor--;
		}
		template<typename T>
		typename enable_if<is_integral<T>::value && is_unsigned<T>::value, fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			while (get() < '0' || c > '9');
			do {
				x = (x << 3) + (x << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<is_integral<T>::value && is_signed<T>::value, fast_reader_t&>::type
		inline operator>>(T &x) {
			typename make_unsigned<T>::type x_ = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			}
			do {
				x_ = (x_ << 3) + (x_ << 1) + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			x = x_;
			if (sign) {
				x = -x;
			}
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(string &x) {
			x = "";
			while (get() <= 32);
			do {
				x += c;
			} while (get() > 32);
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		inline fast_reader_t &operator>>(char *x) {
			while (get() <= 32);
			do {
				*(x++) = c;
			} while (get() > 32);
			*x = 0;
			#ifndef fast_is_jump_invisible
			unget();
			#endif
			return *this;
		}
		template<typename T>
		typename enable_if<is_floating_point<T>::value, fast_reader_t&>::type
		inline operator>>(T &x) {
			x = 0;
			bool sign = false;
			while ((get() < '0' || c > '9') && c != '-' && c != '+' && c != '.');
			if (c == '-') {
				sign = true;
				get();
			} else if (c == '+') {
				get();
			} else if (c == '.') {
				unget();
			}
			if (c != '.') do {
				x = x * 10 + (c ^ '0');
			} while (get() >= '0' && c <= '9');
			if (c == '.') {
				T f = 0.1;
				while (get() >= '0' && c <= '9') {
					x += (c ^ '0') * f;
					f /= 10;
				}
			}
			if (sign) {
				x = -x;
			}
			unget();
			return *this;
		}
	};
	fast_reader_t<1 << 22> ewin;
}
template<typename T_key,
		 typename T_value,
		 typename head_container = vector<size_t>,
		 typename nxt_container = vector<size_t>,
		 typename data_container = vector<T_value>,
		 typename index_type = size_t>
struct basic_fs {
	// front star, without initialization
	data_container data;
	nxt_container nxt;
	head_container head;
	index_type cnt;
	basic_fs() : cnt(0) {}
	struct data_t {
		T_key key;
		basic_fs* base;
		struct iterator {
			index_type pos;
			data_t* base;
			T_value &operator*() {
				return base->base->data[pos];
			}
			iterator &operator++() {
				pos = base->base->nxt[pos];
				return *this;
			}
			operator index_type&() {
				return pos;
			}
		};
		iterator end() {
			return {0, this};
		}
		iterator begin() {
			return {base->head[key], this};
		}
		void push_back(const T_value &value) {
			base->data[++base->cnt] = value;
			base->nxt[base->cnt] = base->head[key];
			base->head[key] = base->cnt;
		}
		bool empty() {
			return base->head[key] == 0;
		}
		size_t size() {
			size_t ans = 0;
			for (size_t i = base->head[key]; i; i = base->nxt[i]) {
				ans++;
			}
			return ans;
		}
		void clear() {
			base->head[key] = 0;
		}
		friend ostream &operator<<(ostream &os, const data_t &a) {
			os << "[";
			size_t i = a.base->head[a.key];
			while (i) {
				os << a.base->data[i];
				i = a.base->nxt[i];
				if (i) {
					os << ",";
				}
			}
			return os << "]";
		}
	};
	data_t operator[](const T_key &x) {
		return {x, this};
	}
};
template<typename T,
		 size_t index_range,
		 size_t value_size = index_range>
using array_fs = basic_fs<size_t,
						  T,
						  int[index_range],
						  int[value_size],
						  T[value_size],
						  int>;
#if 1 // 0 : use unsigned char[] to alloc, 1 : use new to alloc
	#define heap_alloc(x) (new(x))
	#define with_delete 1 // 0 : no delete, 1 : have delete
#else
	#define heap_alloc(x) ((x*)(memo + (current_alloc += sizeof(x))))
	unsigned char memo[100000005];
	size_t current_alloc;
	#define with_delete 0 // can't change
#endif
template<typename T>
struct heap { // compare(father, son) == false
	struct node {
		node *father, *left_son, *right_son;
		T value;
		signed long long dist;
	};
	node *root;
	size_t sz;
	heap() : root(nullptr), sz(0) {}
	heap(const heap &other, node *Root)
		: root(Root),
		  sz(other.sz) {}
	void pop() {
		size_t new_size = sz - 1;
		if (root->left_son) root->left_son->father = nullptr;
		if (root->right_son) root->right_son->father = nullptr;
		heap left_subtree(*this, root->left_son), right_subtree(*this, root->right_son);
		node *new_root = merge(left_subtree, right_subtree).root;
		root = new_root;
		sz = new_size;
	}
	const T &top() const {
		return root->value;
	}
	void push(const T &value) {
		size_t new_size = sz + 1;
		heap other;
		other.root = heap_alloc(node);
		other.root->dist = 0;
		other.root->father = other.root->left_son = other.root->right_son = nullptr;
		other.root->value = value;
		merge(*this, other);
		sz = new_size;
		return;
	}
	void join(heap &other) {
		size_t new_size = sz + other.sz;
		merge(*this, other);
		sz = new_size;
	}
	void pushup(node *current_node) {
		#define get_dist(x) ((x) ? (x)->dist : -1)
		if (get_dist(current_node->left_son) < get_dist(current_node->right_son)) {
			swap(current_node->left_son, current_node->right_son);
		}
		current_node->dist = get_dist(current_node->right_son) + 1;
		#undef get_dist
	}
	template<typename T_>
	friend heap<T_> &merge(heap<T_> &x, heap<T_> &y);
};
template<typename T_>
heap<T_> &merge(heap<T_> &x, heap<T_> &y) {
	if (!x.root) swap(x, y);
	if (!y.root) return x;
	if (x.root->value < y.root->value) {
		swap(x.root, y.root);
		swap(x.sz, y.sz);
	}
	heap<T_> right_subtree(x, x.root->right_son);
	x.root->right_son = merge(right_subtree, y).root;
	x.root->right_son->father = x.root;
	x.pushup(x.root);
	return x;
}
#undef with_delete
#undef heap_alloc
#define int long long
using fast_ios::ewin;
#define cin ewin

#define float double
#define LIM (float)2e9
#define MAXN 200005
heap<pair<float, int> > q[MAXN];
array_fs<int, MAXN> son;
int n, fa[MAXN], a[MAXN];
float ans[MAXN];
signed main() {
	cin >> n;
	for (int i = 2; i <= n; i++) {
		cin >> fa[i];
		son[fa[i]].push_back(i);
	}
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	for (int i = n; i >= 1; i--) {
		for (int j : son[i])
			q[i].join(q[j]);
		float final_y = LIM, pos = LIM + a[i];
		int k = 1;
		while (true) {
			float delta_y = 1e18;
			if (q[i].sz)
				delta_y = k * (pos - q[i].top().first);
			if (delta_y >= final_y) {
				q[i].push({pos - final_y / k, k});
				break;
			}
            k += q[i].top().second;
            pos = q[i].top().first;
            final_y -= delta_y;
            q[i].pop();
		}
		ans[i] = q[i].top().first;
	}
	for (int i = 1; i <= n; i++)
		printf("%.6lf\n", ans[i]);
	return 0;
}
```
:::
