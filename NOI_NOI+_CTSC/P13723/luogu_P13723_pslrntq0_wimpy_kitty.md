# 题意
现在有若干个大学的名字，然后有一些约束条件 $(x,y)$，给出一些新闻，求是否对于每一个约束条件都满足 $x$ 在该新闻中的出现次数等于 $y$ 在该新闻中的出现次数。
# 做法
本题需要使用哈希解决。

考虑对于每一个约束条件，记 $num_x$ 为 $x$ 的出现次数，那么我们对于一个约束条件也就是要求 $num_x - num_y = 0$，那么对于多个约束条件，我们可以给每一个约束条件赋一个随机权值，对于 $x$ 能被匹配到的位置增加 $val_j$，$y$ 能被匹配的位置增加 $val_j$，其中 $val_j$ 为第 $j$ 个约束条件的随机权值，那么这样我们对于每一个询问，直接暴力匹配，经过的结点均加上他的权值，如果最后的权值为 $0$，那么就说明所有的约束条件都满足，否则输出 no。
# 代码
```cpp
//表达不一定足够清晰，可以看代码理解
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <stdio.h>
#include <vector>
#include <cmath>
#include <queue>
#include <stack>
#include <random>
#include <time.h>
#define ll long long

using namespace std;
const int N = 1e6 + 9;
int n, m, k, cnt, endpos[N], val[N];
int siz[N], vis[N], B[N], num[N];
vector <int> e[N];

struct ACAM {
	int son[27], fail, sum;
	#define son(x, i) tr[x].son[i]
	#define fail(x) tr[x].fail
	#define sum(x) tr[x].sum
}tr[N];

inline int getnum(char s) {
	if (s == ' ') return 26;
	return s - 'a';
}

inline void Insert(string str, int id) {
	int now = 0;
	for (auto i: str) {
		int p = getnum(i);
		if (!son(now, p))
			son(now, p) = ++ cnt;
		now = son(now, p);
	}
	
	endpos[id] = now;
}
inline void getfail() {
	queue <int> que;
	for (int i = 0; i < 27; i++) {
		if (!son(0, i)) continue;
		que.push(son(0, i));	
	}

	while (que.size()) {
		int now = que.front();
		que.pop();
		
		sum(now) += sum(fail(now));
		for (int i = 0; i < 27; i ++) {
			if (!son(now, i)) {
				son(now, i) = son(fail(now), i);
			}else {
				fail(son(now, i)) = son(fail(now), i);
				que.push(son(now, i));
			}
		}
	}
}

int main() {
	mt19937_64 rnd(19260817);

	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	string src;
	cin >> n >> m >> k;
	
	getline(cin, src);
	for (int i = 1; i <= n; i ++) {
		getline(cin, src);
		Insert(src, i);
	}

	for (int i = 1; i <= m; i ++)
		val[i] = rnd();
	for (int i = 1; i <= m; i ++) {
		int x, y;
		cin >> x >> y;
		sum(endpos[x]) += val[i];
		sum(endpos[y]) -= val[i];
	}

	getfail();

	getline(cin, src);
	for (int i = 1; i <= k; i ++) {
		getline(cin, src);
		ll ansum = 0;
		int now = 0;
		for (auto j: src) {
			int p = getnum(j);
			now = son(now, p);
			ansum += sum(now);
		}
		if (ansum) cout << "no" << endl;
		else cout << "yes" << endl;
	}
	
	return 0;
}

```
