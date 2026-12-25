#### 大体思路：

字典序贪心，转判定。

判定找充要，用两个必要拼起来。

#### 具体思路：

首先考虑字典序，显然考虑字典序贪心。

然后问题就转换为打开某个箱子后，剩下能否全部打开。

考虑怎么判定这问题：

- 首先显然必须要求对于每一类钥匙，【剩余的钥匙数量】大于等于【需要这类钥匙开的箱子数量】。
  
- 我们必须能对于所有仍被需要（有未开的箱子需要）的钥匙种类，都能通过不停的打开箱子找到至少一把这样的钥匙。

我们直接考虑它是充要条件：

- 证明比较复杂，直接跳过，可以参考 [官解](https://zibada.guru/gcj/2013qr/problems/#analysis-D)。

- 仔细看了下，写得挺详细的，只要有点英文功底应该都能看懂。

考虑一下实现：

- 字典序枚举是 $O(n^2)$ 的，可以接受。
  
- 判定复杂度直接 bfs 也是可以做到 $O(n)$ 左右的，总复杂度可过。

#### Code：

```cpp
/*
start from 

accepted at 

used time: 
*/
#include<bits/stdc++.h>
using u8 = uint8_t; using u16 = uint16_t; using u32 = uint32_t; using u64 = uint64_t; using i8 = int8_t; using i16 = int16_t; using i32 = int32_t; using i64 = int64_t;
#define ll long long
using namespace std;

bool ST;

const int Maxn = 205;

namespace Josh_zmf {
	
	int K, N, have[Maxn], left_keys[Maxn], bel[Maxn]; bool bj[Maxn];
	vector <int> open[Maxn], contain[Maxn];

	inline bool check() {
		// printf("check()\n");
		// 判断【剩余的钥匙数量】大于等于【需要这类钥匙开的箱子数量】
		for(int i=1; i<=N; i++) {
			if(bj[i])	continue; // 不需要被打开了
			if(!left_keys[bel[i]]) {
				for(int j=1; j<i; j++) {
					if(!bj[j])	left_keys[bel[j]]++;
				}
				return 0;
			}
			left_keys[bel[i]]--;
		}
		for(int i=1; i<=N; i++) {
			if(!bj[i])	left_keys[bel[i]]++;
		}
		// 判断所有仍被需要（有未开的箱子需要）的钥匙种类，都能通过不停的打开箱子找到至少一把这样的钥匙。
		// for(int i=1; i<=N; i++) if(!bj[i]) 
		static queue <int> q; static bool vis[Maxn];
		for(int x=1; x<=N; x++) { // 枚举所有钥匙
			vis[x] = 0;
			if(have[x])	q.push(x), vis[x] = 1;
		}
		for(int x; !q.empty(); ) {
			x = q.front(), q.pop();
			for(int i: open[x]) {
				if(bj[i])	continue;
				for(int y: contain[i]) {
					if(!vis[y])	vis[y] = 1, q.push(y);
				}
			}
		}
		for(int i=1; i<=N; i++) {
			if(bj[i])	continue;
			if(!vis[bel[i]])	return 0;
		}
		// puts("okay");
		return 1;
	}

	inline int main() {
	#if defined(ONLINE_JUDGE) && ONLINE_JUDGE == 1
		static int Case = 0;
		cout<< "Case #"<< ++Case<< ": ";
	#endif
		cin>> K>> N;
		for(int i=1; i<=N; i++) {
			have[i] = left_keys[i] = bj[i] = 0;
			open[i].clear(), contain[i].clear();
		}
		for(int i=1, x; i<=K; i++)	cin>> x, have[x]++, left_keys[x]++;
		for(int i=1, need, len; i<=N; i++) {
			cin>> need>> len, bel[i] = need, open[need].push_back(i);
			for(int x; len--; )	cin>> x, contain[i].push_back(x), left_keys[x]++;
			// printf("i:%d, bel:%d, contain::", i, bel[i]);
			// for(int x: contain[i])	printf("%d, ", x);
			// puts("");
		}
		if(!check()) {
		#if defined(ONLINE_JUDGE) && ONLINE_JUDGE == 1
			return cout<< "IMPOSSIBLE\n", 0;
		#else
			return cout<< "No\n", 0;
		#endif
		}
	#ifndef ONLINE_JUDGE
		cout<< "Yes\n";
	#endif
		for(int T=1; T<=N; T++) {
			// printf("T:%d\n", T);
			bool flag = 0;
			for(int i=1; i<=N; i++) {
				if(bj[i])	continue; // 已经被打开了
				if(!have[bel[i]])	continue; // 没有可以打开的钥匙
				// printf("- i:%d\n", i);
				bj[i] = 1, have[bel[i]]--, left_keys[bel[i]]--;
				for(int x: contain[i])	have[x]++;
				if(check()) { cout<< i<< ' ', flag = 1; break; }
				bj[i] = 0, have[bel[i]]++, left_keys[bel[i]]++;
				for(int x: contain[i])	have[x]--;
			}
			if(!flag)	assert(0);
			// printf("opened box:");
			// for(int i=1; i<=N; i++) if(bj[i]) printf("%d, ", i);
			// puts("");
			// printf("have keys now: ");
			// for(int x=1; x<=N; x++) if(have[x]) printf("{key:%d, cnt:%d}, ", x, have[x]);
			// for(int x=1; x<=N; x++) {
			// 	for(int j=1; j<=have[x]; j++)	printf("%d, ", x);
			// }
			// puts("");
		}
		cout<< '\n';
		return 0;
	}

} bool ED;


int main() {
#if defined(ONLINE_JUDGE) && ONLINE_JUDGE == 1

#elif defined(Debugging)
	freopen("../__IO__/key.in", "r", stdin);
#elif !defined(LOCAL)
	freopen("key.in", "r", stdin);
	freopen("key.out", "w", stdout);
#else
	freopen("../__IO__/key3.in", "r", stdin);
	freopen("../__IO__/key.out", "w", stdout);
#endif
	int st = clock(), T; cin>> T;
	while(T--)	Josh_zmf::main();
#ifndef Debugging
	cerr<< "time:: "<< clock()-st<< "ms\n";
	cerr<< "Static Memory:: "<< (int)(abs(&ST-&ED)/1024./1024)<< "MB\n";
#endif
	return 0;
}

```
