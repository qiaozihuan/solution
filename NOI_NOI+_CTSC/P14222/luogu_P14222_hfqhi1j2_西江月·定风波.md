虽然调了有点久，但是还是很喜欢这道题。可能对于大神们来说这题比较套路，但尽管如此，我依然认为这是一道 educational 的好题。

首先会发现，不确定 $v$ 是非常难做的，既然是要求 $v$ 最小，自然而然可以想到二分。这是非常好想的一步，但是做完这一步问题就来了：如何 check 呢？

先对时间离散化，记录每一个时间点。那么如果同一个时间出现了 $\geq 3$ 枚硬币，就不用二分了，答案就为 $-1$。

接着考虑二分时定 $v$ 的情况下怎么做。我们进行分类讨论，讨论当前时间点有几枚硬币，以及和机器人的关系。

+ 当前有一枚硬币，并且这枚硬币不能被机器人取到。显然不合法。

+ 当前有一枚硬币，并且这枚硬币只能被一个机器人取到。显然把能取到的机器人移过去。

+ 当前有两枚硬币，但存在一枚不能被任意一个机器人取到，或者存在一个机器人不能取到任意一枚硬币。显然不合法。

+ 当前有两枚硬币，且存在一枚硬币只能被一个机器人取到。那么这枚硬币唯一确定了，另一枚分给另一个机器人也就唯一确定了。

接下来就是比较难的情况了，也是本题 educational 的点。

首先考虑两枚硬币且两个机器人都能取到的情况。我们会发现一个重要的事实：我们并不关心两个机器人本身，而只关心两个机器人能走到的的位置。所以当两枚硬币存在一种方案被取的时候，我们完全可以直接把两个机器人的位置分别移到两个硬币的位置，而不用关心机器人和硬币的对应关系。因为机器人相同，swap 两个机器人的位置对答案是丝毫没有影响的。

既然这样，可以发现最后一种情况也就迎刃而解了：让一个机器人移动到硬币的位置，另一个机器人下一次能够走到原来两机器人能走到位置的并集。因为硬币两个机器人都能取到，所以原来两机器人位置一定有交，换句话说，新的并集一定是一段区间。

于是我们只需要维护两个机器人当前能够走到的位置，根据上面的分类讨论更新。

小心爆 `int`。

```cpp
#include<bits/stdc++.h>
using namespace std;
int T, n, cnt;
struct coin{
	int t, x;
}a[1000005];
vector<int> vec[1000005];
int t[1000005];
bool inr(int l, int r, int pos){
	return (pos >= l && pos <= r);
}
bool outr(int l, int r, int pos){
	return (pos < l || pos > r);
}
bool check(int k){
	long long l, r, L, R;
	l = L = 0, r = R = 1e9;
	for (int i = 1; i <= cnt; i++){
		l -= 1ll * k * (t[i] - t[i - 1]), r += 1ll * k * (t[i] - t[i - 1]);
		L -= 1ll * k * (t[i] - t[i - 1]), R += 1ll * k * (t[i] - t[i - 1]);
		if (l < 0)
			l = 0;
		if (L < 0)
			L = 0;
		if (r > 1e9)
			r = 1e9;
		if (R > 1e9)
			R = 1e9; 
		if (vec[i].size() == 1){//一枚硬币 
			int pos = a[vec[i][0]].x;
			if (outr(l, r, pos) && outr(L, R, pos))
				return 0;
			else if (inr(l, r, pos) && outr(L, R, pos))
				l = r = pos;
			else if (outr(l, r, pos) && inr(L, R, pos))
				L = R = pos;
			else{
				if (l < L)
					L = l;
				if (r > R)
					R = r;
				l = r = pos;
			}
		}else if (vec[i].size() == 2){//两枚硬币 
			int pos = a[vec[i][0]].x, ppos = a[vec[i][1]].x;
			if (outr(l, r, pos) && outr(L, R, pos))
				return 0;
			else if (outr(l, r, ppos) && outr(L, R, ppos))
				return 0;
			else if (outr(l, r, ppos) && outr(l, r, pos))
				return 0;
			else if (outr(L, R, ppos) && outr(L, R, pos))
				return 0;
			else{
				l = r = pos;
				L = R = ppos;
			}
		}
	}
	return 1;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> T;
	while (T--){
		cin >> n;
		for (int i = 1; i <= n; i++)
			cin >> a[i].t >> a[i].x;
		for (int i = 1; i <= cnt; i++)
			vec[i].clear();
		cnt = 0;
		sort(a + 1, a + 1 + n, [](coin x, coin y){return x.t < y.t;});
		for (int i = 1; i <= n; i++){
			if (a[i].t != a[i - 1].t){
				++cnt;
				t[cnt] = a[i].t;
			}
			vec[cnt].emplace_back(i);
		}
		bool chk = 0;
		for (int i = 1; i <= cnt; i++)
			if (vec[i].size() >= 3){
				chk = 1;
				break;
			}
		if (chk){
			cout << "-1\n";
			continue;
		}
		int l = 0, r = 1e9, ans;
		while (l <= r){
			int mid = (l + r) >> 1;
			if (check(mid))
				ans = mid, r = mid - 1;
			else
				l = mid + 1;
		}
		cout << ans << "\n";
	}
	return 0;
}
```
