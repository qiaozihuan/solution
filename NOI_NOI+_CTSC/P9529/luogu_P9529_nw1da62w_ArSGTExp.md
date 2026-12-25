你考虑先给出一个暴力的解法：先随便拿出一个团子分配给第一个团子串，此时剩下的能够构成 $M - 1$ 个单独的团子串，然后对于每个团子暴力 check，如果拿出它，能构成的团子串个数仍为 $M - 1$，那么这个团子就可以分配给第一个团子所在的串，直接取出，否则放回去。完成一个串之后考虑 $M - 1$ 个串的子问题，最坏次数 $N^2M^2$（每个串花费次数最多大约为 $\frac{N \times (NM - M + M)}{2} = O(N^2M)$，$M$ 个串）。

你发现这个做法也太笨了，考虑乱搞，random_shuffle 一下你的查询点的顺序，考虑分析现在的期望次数：只剩下一种团子（即现在团子串有 $N - 1$ 个团子）时，期望选取次数严格小于 $\frac{NM}{M} = N$，剩下两种时，期望选取次数严格小于 $\frac{NM}{2M} = \frac{N}{2}$，类推下去，最后完成一个串的次数是 $\sum_{i = 1}^{M} \frac{N}{i} = O(N \log M)$。剩下的是一个 $N - 1$ 个串的子问题，总次数 $O(NM \log M)$，反正是肯定能过，但是我碰上小概率事件了。

![](https://cdn.luogu.com.cn/upload/image_hosting/ekkgwlut.png)

两遍代码完全一样。

```cpp
#include <vector>
#include <random>
#include <chrono>
#include <algorithm>
using namespace std;

void Solve(int N, int M);

int Query(const std::vector<int> &x);
void Answer(const std::vector<int> &a);

random_device rd;
mt19937 r(rd());

void popf(vector<int> &a) { a.erase(a.begin()); }

void Solve(int N, int M) {
	vector<int> S;
	for(int i = 1; i <= N * M; i++) S.push_back(i);
	for(int i = 1; i < M; i++) {
		vector<int> dango;
		dango.push_back(S[0]);
		popf(S);
		shuffle(S.begin(), S.end(), r);
		int cnt = 1;
		while(cnt < N) {
			int t = S[0];
			popf(S);
			if(Query(S) == M - i) dango.push_back(t), cnt++;
			else S.push_back(t);
		}
		Answer(dango);
	}
	Answer(S);
}
```
