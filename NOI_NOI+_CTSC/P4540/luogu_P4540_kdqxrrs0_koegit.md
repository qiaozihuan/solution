本题数据过水，大部分提交都是**搜索+剪枝**的代码，很难通过以下Hack数据。
:::info[Hack #1]
```
9 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14
1 1 5 1000
2 2 5 1000
3 3 5 1000
4 4 5 1000
5 5 5 1000
6 6 5 1000
7 7 5 1000
8 8 5 1000
9 9 5 1000
10 10 5 1000
11 11 5 1000
12 12 5 1000
13 13 5 1000
14 14 5 1000
```
```
14000
```

:::
:::info[Hack #2]
```
9 14
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14	
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
14 1 2 3 4 5 6 7 8 9 10 11 12 13 14 
1 5 5 1
2 6 5 2
3 7 5 4
4 8 5 8
5 9 5 16
6 10 5 32
7 11 5 64
8 12 5 128
9 13 5 256
10 14 5 512
11 15 5 1024
12 16 5 2048
13 17 5 4096
14 18 5 8192
```
```
8456
```
:::
这里提供一份**随机化**代码。
# 题意
有 $n$ 个人，$m$ 个任务。

每个人能处理的任务是特定的，且在同一时间只能处理一项任务。

每个任务有对应起止时间、要求参与的人数、收益。

求最大总收益。
# 思路
假设有一个数组记录处理 $n$ 个人的顺序，同时对于每个人，也有一个数组记录他处理各项任务的顺序。

当上述顺序都确定时，可以直接模拟求出该顺序下的总收益。

所以考虑对其操作顺序进行随机化，每次在当前最优解的情况下随机扰动并计算其收益。
# 代码
```cpp
#include<bits/stdc++.h>
#define N 20
using namespace std;

int n, m, order[N], p[N];
int val, nval;
int sol[N][N], cnt[N];
bool f[N][N];
vector<int> a[N];
struct nordere {
	int b, e, p, r;
} mis[N];

int cal() {
	int ret = 0;
	memset(cnt, 0, sizeof cnt);
	// cnt记录每个任务当前的参与人数 
	for(int i = 1; i <= n; i++) {
		int x = p[i];
		sol[x][0] = 0;
		// sol记录每个人实际处理了的任务 
		random_shuffle(a[x].begin(), a[x].end());
		// 随机化任务的处理顺序
		for(auto j : a[x]) {
			// 第 x个人 第 j号任务 
			if(cnt[j] == mis[j].p) continue;
			bool flag = 0;
			for(int k = 1; k <= sol[x][0]; k++) 
				if(f[sol[x][k]][j] == 0) {
					flag = 1;
					break;
				}
			if(flag) continue;
			sol[x][++sol[x][0]] = j;
			cnt[j]++;
			if(cnt[j] == mis[j].p) ret += mis[j].r;
		}
	}
	return ret;
}

signed main() {
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> m;
	srand(20100818);
	for(int i = 1; i <= n; i++) {
		int s, x;
		cin >> s;
		order[i] = i;
		for(int j = 1; j <= s; j++) {
			cin >> x;
			a[i].push_back(x);
		}
	}
	
	for(int i = 1; i <= m; i++) {
		cin >> mis[i].b >> mis[i].e >> mis[i].p >> mis[i].r;
		for(int j = 1; j < i; j++) {
			if(mis[j].b > mis[i].e || mis[j].e < mis[i].b)
				// f记录任务之间的冲突关系 
				f[i][j] = f[j][i] = 1;
		}
	}
	
	random_shuffle(order + 1, order + 1 + n);
	// order记录处理n个人的最优顺序 
	while((double) clock() / CLOCKS_PER_SEC < 0.95) {
		memcpy(p, order, sizeof(int) * (n + 1));
		swap(p[rand() % n + 1], p[rand() % n + 1]);
		// 对当前最优解随机扰动 
		// p记录随机扰动后的最优解 
		nval = cal();
		if(nval > val) {
			val = nval;
			memcpy(order, p, sizeof(int) * (n + 1));
		}
	}
	
	cout << val;
	
	cout.flush();
	return 0;
}
```
:::success[submission]{open}
[link](https://www.luogu.com.cn/record/293501288)
:::
