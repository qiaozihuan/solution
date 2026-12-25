大模拟。愤怒！

首先维护一些基本的信息。

#### 1. 封装变量/结构体

一个变量拥有以下信息：

- 占据空间大小
- 对齐要求
- 类型名称
- 变量名称

一个结构体拥有以下信息：

- 占据空间大小
- 对齐要求
- 类型名称
- 结构体内包含的变量

直接按定义维护即可。

```cpp
struct vari {
	ll len, align_len;
	string opt, name;
};

struct stru {
	ll len, align_len; string name;
	vector<vari> v;
	stru() { len = align_len = 0; name = ""; v.clear(); }
} all;
```

整个储存空间也可以视为一个结构体，这样可以大大减少编码难度。

接下来我们需要通过名称查询结构体或基本变量类型，容易用 map 解决。

```cpp
map<string, int> bas;
map<string, stru> mp;
```

基本类型只需要获取大小，所以不需要动用结构体。

#### 2. 对齐

直接根据题面模拟，设当前可用空间开头为 $n$，对齐要求为 $x$，可以得到实际储存位置为 $\left\lceil\dfrac nx\right\rceil\times x$。

```cpp
template
<typename T>
inline 
void align(T &n, int x) {
	n = (ll)ceil((long double)n / x) * x;
}
```

- - -

然后就是操作部分。

#### 1. 声明结构体

逐个读入变量，在插入时维护当前可用空间起始位置以及最大对齐要求。插入到对应的 vector 中后对齐即可。

```cpp
if (opt == 1) {
	cin >> s >> k; stru tmp; tmp.name = s;
	for (int i = 1, len; i <= k; i++) {
		cin >> t >> p; vari tp; tp.opt = t, tp.name = p;
		if (bas[t]) tp.len = tp.align_len = bas[t];
		else tp.len = mp[t].len, tp.align_len = mp[t].align_len;
		tmp.align_len = max(tmp.align_len, tp.align_len), tmp.v.push_back(tp);
		align(tmp.len, tp.align_len), tmp.len += tp.len;
	}
	align(tmp.len, tmp.align_len), mp[s] = tmp;
	printf("%lld %lld\n", tmp.len, tmp.align_len);
}
```

#### 2. 定义变量

先动态算出当前所有变量所占空间的末尾，再进行插入。记得要对齐。

```cpp
if (opt == 2) {
	cin >> t >> p, ans = 0;
	for (vari x : all.v) align(ans, x.align_len), ans += x.len;
	align(ans, bas[t] ? bas[t] : mp[t].align_len);
	all.v.push_back({ bas[t] ? bas[t] : mp[t].len, bas[t] ? bas[t] : mp[t].align_len, t, p });
	printf("%lld\n", ans);
}
```

#### 3. 访问成员

先把字符串以 $\verb!.!$ 为间隔拆开（例如样例 $\verb!x.ba.ab!$ 拆成 $\verb!x!$，$\verb!ba!$，$\verb!ab!$）。从所有变量所在的结构体 $\verb!all!$ 开始，暴力寻找每个元素，同时更新当前的空间头。不断向下寻找即可。

```cpp
if (opt == 3) {
	cin >> s, ans = 0; stru tmp = all;
	for (int i = 0, j; i < s.length(); i = j + 1) {
		for (j = i; j < s.length() && s[j] != '.'; j++);
		t = s.substr(i, j - i);
		for (vari x : tmp.v) {
			align(ans, x.align_len);
			if (x.name == t) { tmp = mp[x.opt]; break; }
			ans += x.len;
		}
	}
	printf("%lld\n", ans);
}
```

#### 4. 访问空间

最脑溢血的一集。

往下找的过程跟 #3 是一致的，而无解情况有两种：

- 空间被对齐空掉了
- 空间太往后了，没存东西

一定要记得这两种都要判。

```cpp
for (; ;) {
	for (vari x : tmp.v) {
		sum = ans, align(sum, x.align_len);
		if (sum <= ret && ret < sum + x.len) {
			ans = sum, sum += x.len;
			if (bas[x.opt]) { tmp.name = "?"; break; } // 返回标记 
			tmp = mp[x.opt]; break;
		}
		if (sum > ret) { f = 0; break; } // 被空出来了 
		ans = sum + x.len;
	}
	if (sum <= ret) f = 0; // 太往后了 
	if (tmp.name == "?" || !f) break;
}
if (!f) { puts("ERR"); continue; }
```

如果判定有解，那么按照同样的方法往下一层一层找。

```cpp
for (ans = 0, tmp = all; ;) {
	for (vari x : tmp.v) {
		sum = ans, align(sum, x.align_len);
		if (sum <= ret && ret < sum + x.len) {
			if (tmp.name != "all") putchar('.'); // 判断是否是第一层的变量。
			ans = sum, cout << x.name;
			if (bas[x.opt]) { tmp.name = "?"; break; }
			tmp = mp[x.opt]; break;
		}
		ans = sum + x.len;
	}
	if (tmp.name == "?") break;
}
puts("");
```

然后这题就结束了。

# AC 代码

3KB 的答辩。

```cpp
#include <bits/stdc++.h>

typedef long long ll;

using namespace std;

const int MAXN = 1e5 + 10;

struct vari {
	ll len, align_len;
	string opt, name;
};

struct stru {
	ll len, align_len; string name;
	vector<vari> v;
	stru() { len = align_len = 0; name = ""; v.clear(); }
} all;

map<string, int> bas;
map<string, stru> mp;

template
<typename T>
inline 
void align(T &n, int x) {
	n = (ll)ceil((long double)n / x) * x;
}

int n, k, opt; string s, t, p;

ll ans, sum, ret; bool f;

int main() {
	freopen("struct.in", "r", stdin);
	freopen("struct.out", "w", stdout);
	bas["byte"] = 1, bas["short"] = 2;
	bas["int"] = 4, bas["long"] = 8, all.name = "RiAKIOI";
	for (scanf("%d", &n); n--;) {
		scanf("%d", &opt);
		if (opt == 1) {
			cin >> s >> k; stru tmp; tmp.name = s;
			for (int i = 1, len; i <= k; i++) {
				cin >> t >> p; vari tp; tp.opt = t, tp.name = p;
				if (bas[t]) tp.len = tp.align_len = bas[t];
				else tp.len = mp[t].len, tp.align_len = mp[t].align_len;
				tmp.align_len = max(tmp.align_len, tp.align_len), tmp.v.push_back(tp);
				align(tmp.len, tp.align_len), tmp.len += tp.len;
			}
			align(tmp.len, tmp.align_len), mp[s] = tmp;
			printf("%lld %lld\n", tmp.len, tmp.align_len);
		}
		if (opt == 2) {
			cin >> t >> p, ans = 0;
			for (vari x : all.v) align(ans, x.align_len), ans += x.len;
			align(ans, bas[t] ? bas[t] : mp[t].align_len);
			all.v.push_back({ bas[t] ? bas[t] : mp[t].len, bas[t] ? bas[t] : mp[t].align_len, t, p });
			printf("%lld\n", ans);
		}
		if (opt == 3) {
			cin >> s, ans = 0; stru tmp = all;
			for (int i = 0, j; i < s.length(); i = j + 1) {
				for (j = i; j < s.length() && s[j] != '.'; j++);
				t = s.substr(i, j - i);
				for (vari x : tmp.v) {
					align(ans, x.align_len);
					if (x.name == t) { tmp = mp[x.opt]; break; }
					ans += x.len;
				}
			}
			printf("%lld\n", ans);
		}
		if (opt == 4) {
			cin >> ret, ans = 0; stru tmp = all; f = 1;
			for (; ;) {
				for (vari x : tmp.v) {
					sum = ans, align(sum, x.align_len);
					if (sum <= ret && ret < sum + x.len) {
						ans = sum, sum += x.len;
						if (bas[x.opt]) { tmp.name = "?"; break; } 
						tmp = mp[x.opt]; break;
					}
					if (sum > ret) { f = 0; break; } 
					ans = sum + x.len;
				}
				if (sum <= ret) f = 0; 
				if (tmp.name == "?" || !f) break;
			}
			if (!f) { puts("ERR"); continue; }
			for (ans = 0, tmp = all; ;) {
				for (vari x : tmp.v) {
					sum = ans, align(sum, x.align_len);
					if (sum <= ret && ret < sum + x.len) {
						if (tmp.name != "RiAKIOI") putchar('.');
						ans = sum, cout << x.name;
						if (bas[x.opt]) { tmp.name = "?"; break; }
						tmp = mp[x.opt]; break;
					}
					ans = sum + x.len;
				}
				if (tmp.name == "?") break;
			}
			puts("");
		}
	}
}
```
