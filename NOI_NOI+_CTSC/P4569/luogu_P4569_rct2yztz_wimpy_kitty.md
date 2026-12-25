# 题意
给出一些串 $s_i$，定义一个串 $T$ 的代价为将 $T$ 划分为若干串使得子串为 $s_i$ 的子串数量最多的数量。  
求长度为 $len$ 的所有串中随机取一个，代价的期望是多少。  
$N \le 5, \sum\limits_{i = 1}^n|s_i|\le 75,len \le 10^9$。
# 做法
考虑这个数据范围能是什么算法，基本上就是矩阵乘法解决，然后发现是多模式串的匹配问题，果断考虑使用 AC 自动机，先把 ACAM 建出来，因为我们需要对代价计算概率、期望，所以先考虑从 DP 入手，设 $dp_{i,j}$ 为在 ACAM 上走了 $i$ 步之后到达 $j$ 号节点的期望，发现很容易转移，但是却无法计算答案，所以考虑不直接拿期望当成 DP 代表的量，可以考虑拿概率去做，那么就可以设定 $dp_{i,j}$ 为 $i$ 步后在 $j$ 节点停留的概率，那么计算答案的方式就可以转化为，当我们遇到了匹配成功的时候（即触碰禁忌），加上触碰的概率，就可以体现我们有这么多的概率触碰一次禁忌，尝试将转移式写出来，发现就是矩阵乘法的转移方程，直接构造矩阵求解即可。
# 代码
```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <climits>
#include <vector>
#include <cmath>
#include <queue>
#define ll long long

using namespace std;
const int N = 77;
int n, len, alpha, cnt, vis[N];
long double p;
struct node {
	int son[26], fail;
	
	#define son(x, i) tr[x].son[i]
	#define fail(x) tr[x].fail
}tr[N];

struct Mat {
	long double a[N][N];

	friend inline Mat operator *(Mat a, Mat b) {
		Mat c;
		memset(c.a, 0, sizeof(c.a));
		for (int i = 0; i <= cnt + 1; i ++)
			for (int j = 0; j <= cnt + 1; j ++)
				for (int k = 0; k <= cnt + 1; k ++)
					c.a[i][j] += a.a[i][k] * b.a[k][j];
		return c;			
	}

	friend inline Mat operator ^(Mat x, int y) {
		Mat res;
		memset(res.a, 0, sizeof(res.a));
		for (int i = 0; i <= cnt + 1; i ++)
			res.a[i][i] = 1;
		while (y) {
			if (y & 1) res = res * x;
			x = x * x; y >>= 1;
		}
		return res;
	}
}base, ans;

inline void Insert(string str) {
	int now = 0;
	for (auto i: str) {
		int p = i - 'a';
		if (!son(now, p))
			son(now, p) = ++ cnt;
		now = son(now, p);
	}
	vis[now] = 1;
	return void();
}
inline void getfail() {
	queue <int> que;
	for (int i = 0; i < alpha; i ++) {
		if (!son(0, i)) continue;
		que.push(son(0, i));
	}
	
	while (que.size()) {
		int now = que.front();
		que.pop();
		
		vis[now] |= vis[fail(now)];
		
		for (int i = 0; i < alpha; i ++) {
			if (!son(now, i)) {
				son(now, i) = son(fail(now), i);
			}else {
				fail(son(now, i)) = son(fail(now), i);
				que.push(son(now, i));
			}
		}
	}
	
	for (int i = 0; i <= cnt; i ++) {
		for (int j = 0; j < alpha; j ++){
			if (vis[son(i, j)]) {
				base.a[i][cnt + 1] += p;
				base.a[i][0] += p;
			}else {
				base.a[i][son(i, j)] += p;
			}
		}
	}
}

int main() {
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin >> n >> len >> alpha;
	for (int i = 1; i <= n; i ++){
		string src;
		cin >> src;
		Insert(src);
	}
	
	p = 1.0 / double(alpha);
	getfail();
	
	base.a[cnt + 1][cnt + 1] = 1;
	ans.a[0][0] = 1;
	
	base = base ^ len;
	ans = ans * base;
	
	printf("%.6Lf", ans.a[0][cnt + 1]);
	
	return 0;
}

```
