我都会做的交互说是。

题意：有一张隐藏的有向图，只告诉你点数和边数，你可以用以下方式进行询问至多 $30000$ 次：

- 给图进行 01 染色，你需要给出两种染色方式，然后交互库会告诉你这两种染色方式 $(c_u,c_v) = (1,0)$ 的个数的大小关系，大于，小于和等于。

求出这个隐藏的图。对于无法确定的情况输出无解。$n\le 600,m\le 1000$

做法：

首先观察到，如果这个图里有环，这个环无论怎么染色贡献都是连续段个数，但是我们把这个环反向发现完全不影响询问答案，此时无解。

那么有解的图应为 DAG，考虑拓扑排序。我们把目前已经遍历到的点全部标为 $1$，那么如果一个点度数为 $0$，我让两个图里遍历到的点都是 $1$，其他点都是 $0$，然后这一个点 $x$ 在第一个图中为 $1$，那么显然如果有度数询问结果就是不相等，否则相等，可以很简单地进行 $O(n^2)$ 的拓扑排序。

当然这里还没完，我们还没有算出来边怎么连。我们考虑取出一个出度为 $0$ 的点 $v$ 时把所有 $u\to v$ 的边找出来。我们假设遍历到的点已经知道自己的出边情况了，那么我们要检验一个 $u$ 是否有 $u\to v$，只需要把 $v$ 的出点和 $u$ 在两个图里都标上 $1$，$v$ 在一个图标上 $0$ 一个图标上 $1$，看是否相等，如果相等说明没边，否则右边，正确性显然。这样我们就可以完成 $O(n^2)$ 的做法。

如何做到更快呢？首先我们注意到检验一个点度数是否为 $0$ 这个东西显然只需要在加边的时候判断即可，这里是 $O(m)$ 的，关键在于优化快速找边。我们发现一个点一个点检验太慢了，我们发现对于一个点集一起检验是可行的，所以我们就可以把没遍历的点都拿出来对点 $v$ 询问是否有边，没边就不用递归，否则分治一下。我们发现这样检验的次数是 $O(m\log n)$ 的，可能会有一点小常数但是问题不大，这样就可以轻松通过了。

代码：

```
#include <bits/stdc++.h>
 #include "voltage.h"
using namespace std;
const int maxn = 1005;
int query(std::vector<int> x, std::vector<int> y) ;
void answer(int a, int b) ;

vector<int> e[maxn];
int n, m; queue<int> q;
vector<pair<int, int> > vec;
vector<int> a, b;
int vis[maxn];
bool chk(int x) {
	a.resize(n), b.resize(n);
	for (int i = 0; i < n; i++)
		if(vis[i])
			a[i] = 1, b[i] = 1;
		else
			a[i] = b[i] = 0;
	b[x] = 1;
	return query(a, b) == 0;
}
vector<int> nw;
void get_unuse() {
	nw.clear();
	for (int i = 0; i < n; i++)
		if(!vis[i])
			nw.push_back(i);
}
void get_edge(int u, int l, int r) {
	if(l > r)
		return ;
	for (int i = 0; i < n; i++)
		a[i] = b[i] = 0;
	for (int i = 0; i < e[u].size(); i++)
		a[e[u][i]] = b[e[u][i]] = 1;
	for (int i = l; i <= r; i++)
		a[nw[i]] = b[nw[i]] = 1;
	a[u] = 1;
	//cout << l << " " << r << " " << nw.size() << endl;
	if(query(a, b) == 0)
		return ;
	if(l == r) {
		e[nw[l]].push_back(u);
	//	cout << nw[l] << " " << u << endl;
		if(chk(nw[l])) {
			q.push(nw[l]);
		//	vis[nw[l]] = 1;
		}
		return ;
	}
	int mid = l + r >> 1;
	get_edge(u, l, mid), get_edge(u, mid + 1, r);
}
bool solve(int N, int M) {
	n = N, m = M; vec.clear();
	while(!q.empty())
		q.pop();
	for (int i = 0; i < n; i++)
		e[i].clear(), vis[i] = 0;
	for (int i = 0; i < n; i++) {
		if(chk(i))
			q.push(i);
	}
	int cnt = 0;
	while(!q.empty()) {
		int u = q.front(); q.pop();
		vis[u] = 1;
	//	cout << u << endl;
		get_unuse();
		get_edge(u, 0, (int)nw.size() - 1);
		cnt++;
	}
	if(cnt != n)
		return 0;
	for (int i = 0; i < n; i++)
		for (int j = 0; j < e[i].size(); j++)
			answer(i, e[i][j]);
	return 1;
}
//#include <cassert>
//#include <cstdio>
//#include <cstdlib>
//#include <iostream>
//#include <string>
//#include <vector>
////
////#include "voltage.h"
//
//namespace {
//
//enum {
//    INVALID_X_LENGTH = 3,
//    INVALID_X_VALUE = 4,
//    INVALID_Y_LENGTH = 5,
//    INVALID_Y_VALUE = 6,
//    QUERY_LIMIT_EXCEEDED = 7,
//    INVALID_ANSWER_VALUE = 8,
//    SAME_ANSWER_VALUE = 9,
//    ANSWER_LIMIT_EXCEEDED = 10,
//    INVALID_ANSWER_COUNT = 11,
//    WRONG_ANSWER_VALUE = 12
//};
//
//const int N_MAX = 500;
//const int QUERY_LIMIT = 30000;
//int QUERY_COUNT = 0;
//int ANSWER_COUNT = 0;
//
//int N, M;
//bool edge_exist[N_MAX][N_MAX];
//bool edge_answered[N_MAX][N_MAX];
//bool returned_value;
//std::vector<std::pair<int, int>> edge;
//std::vector<std::pair<int, int>> answered_edge;
//
//void wrong_answer(int code) {
//    printf("Wrong Answer [%d]\n", code);
//    exit(1);
//}
//
//}  // namespace
//
//int temperature(std::vector<int> voltage) {
//    int res = 0;
//    for (auto [a, b] : edge) {
//        if (voltage[a] == 1 && voltage[b] == 0) {
//            res++;
//        }
//    }
//    return res;
//}
//
//int query(std::vector<int> x, std::vector<int> y) {
//    if ((int)x.size() != N) {
//        wrong_answer(INVALID_X_LENGTH);
//    }
//    for (int v : x) {
//        if (v != 0 && v != 1) {
//            wrong_answer(INVALID_X_VALUE);
//        }
//    }
//    if ((int)y.size() != N) {
//        wrong_answer(INVALID_Y_LENGTH);
//    }
//    for (int v : y) {
//        if (v != 0 && v != 1) {
//            wrong_answer(INVALID_Y_VALUE);
//        }
//    }
//    QUERY_COUNT++;
//    if (QUERY_COUNT > QUERY_LIMIT) {
//        wrong_answer(QUERY_LIMIT_EXCEEDED);
//    }
//    int temp_x = temperature(x);
//    int temp_y = temperature(y);
//    if (temp_x > temp_y) return -1;
//    if (temp_x < temp_y) return 1;
//    return 0;
//}
//
//void answer(int a, int b) {
//    if (!(0 <= a && a <= N - 1)) {
//        wrong_answer(INVALID_ANSWER_VALUE);
//    }
//    if (!(0 <= b && b <= N - 1)) {
//        wrong_answer(INVALID_ANSWER_VALUE);
//    }
//    if (ANSWER_COUNT >= M) {
//        wrong_answer(ANSWER_LIMIT_EXCEEDED);
//    }
//    if (edge_answered[a][b]) {
//        wrong_answer(SAME_ANSWER_VALUE);
//    }
//    ANSWER_COUNT++;
//    answered_edge.emplace_back(a, b);
//    edge_answered[a][b] = true;
//}
//
//int main() {
//    assert(scanf("%d %d", &N, &M) == 2);
//    assert(N > 1);
//
//    for (int i = 0; i < M; i++) {
//        int a, b;
//        assert(scanf("%d %d", &a, &b) == 2);
//        assert(0 <= a && a < N);
//        assert(0 <= b && b < N);
//        assert(a != b);
//        assert(!edge_exist[a][b] && !edge_exist[b][a]);
//        edge.emplace_back(a, b);
//        edge_exist[a][b] = true;
//    }
//
//    returned_value = solve(N, M);
//
//    if (returned_value == true) {
//        if (ANSWER_COUNT != M) {
//            wrong_answer(INVALID_ANSWER_COUNT);
//        }
//        for (auto [a, b] : answered_edge) {
//            if (!edge_exist[a][b]) {
//                wrong_answer(WRONG_ANSWER_VALUE);
//            }
//        }
//    }
//    printf("Accepted: %d %s\n", QUERY_COUNT, returned_value ? "true" : "false");
//    return 0;
//}

```
