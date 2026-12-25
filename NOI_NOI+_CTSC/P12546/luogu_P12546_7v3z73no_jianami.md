$O(n^4)$ dp 优化成 $O(n \log n)$，想都不敢想。

应该写的很详细了。

显然题目需要你让差分序列单增，也就是这玩意是个下凸的。先排序，从小到大插入，很容易想到一个可行性 dp，$f_{i,a,b,c}$ 表示凸函数左边的最大值和次大值（下标）是 $i,a$，右边的是 $b,c$。

注意到 $a = i - 1$ 或 $b = i - 1$，则我们可以记录 $i-1$ 的位置，优化掉一维。

发现 $f$ 里存的是 $0/1$ 也太浪费了，考虑记 $f_{i,0/1,j}$ 表示（最大值是 $i$，$a = i - 1$ 还是 $b = i - 1$，$a,b$ 中的另一个是 $j$），$c$ 的最大值。

继续优化需要观察性质，发现状态有三种结构：

1. $(i,i-1,b,c)$
2. $(i,i-2,i-1,c)$
3. $(i,c,i-1,i-2)$

后两种状态最大的 $c$ 对于每个 $i$ 是唯一的，只有 $n$ 个，容易处理。而状态 1 需要对每个 $b$ 存 $c$ 的最大值，对于每个 $i$ 是一个集合。

考虑 $i+1$ 怎么插入：

对于 $1$ 状态，如果插在左边，则需要满足 $a_i - a_{i - 1} \ge a_{i - 1} - a_{i - 2}$，与 $b,c$ 完全无关，则如果这个满足了，$i+1$ 的状态 1 集合就可以从 $i$ 继承下来；如果插在右边，需要满足 $a_{i+1} \ge 2c - b$，我们需要找到集合中满足这个条件的最大的 $c$，插入后就变成了状态 $3$。

对于 $2$ 状态，如果插在左边，变成状态 $1$，插入该集合；如果插在右边，变成状态 $2$；

对于 $3$ 状态，如果插在左边，变成状态 $1$，插入该集合；如果插在右边，变成状态 $2$；

咋维护插入状态 $1$ 这个事情？其实我们只关注状态中 $2c-b$（设为 $val$） 和 $c$ 的值。为了让未来的状态最优，我们希望 **$c$ 越大越好，$val$ 越小越好**。所以集合里被偏序的状态直接扔掉，则 $val,c$ 均单增。此时在插入新状态$(val',c')$时，我们先二分找到最后一个 $val \le val'$ 的状态，如果这个状态没有偏序新状态，就可以插入，并且把新状态后面被偏序的状态全部删掉。

容易用 `set` 维护。代码中有些地方可能是反过来的。

```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second

using namespace std;

const int N = 6e5 + 10,INF = 1e18;

int n,a[N],f2[N],f3[N];
struct node{
	int val,b;//val = 2b - c;
	bool operator < (const node &tmp) const{
		if(val != tmp.val) return val < tmp.val;
        else return b > tmp.b;
	}
};
multiset <node> st;

//1 : i  i - 1 | c  b
//2 : i  i - 2 | b i - 1 (i + 1)
//3 : i  b | i - 2 i - 1 (i + 1)

void Insert(node p){
	auto tp = st.lower_bound(p);
	if(tp != st.begin()){
		tp = prev(tp);
		if((*tp).b >= p.b) return;
		tp ++;
	}
	while(tp != st.end() && (*tp).b <= p.b) st.erase(tp ++);
	st.insert(p);

}

void solve(){
	cin >> n;
	for(int i = 1;i <= n;i ++) cin >> a[i];
	sort(a + 1,a + n + 1);
	st.clear();
	for(int i = 0;i <= n;i ++) f2[i] = f3[i] = 0;
	st.insert({-INF,1});
	for(int i = 2;i < n;i ++){
		
		auto tp = st.lower_bound({a[i + 1],0});
		if(tp != st.begin()){
			tp = prev(tp);
			f3[i + 1] = max(f3[i + 1],(*tp).b);
		}
		if(a[i + 1] - a[i] < a[i] - a[i - 1]) st.clear();

		if(f2[i]){
			if(a[i + 1] - a[i] >= a[i] - a[i - 2]) Insert({2 * a[i - 1] - a[f2[i]],i - 1});
			if(a[i + 1] - a[i - 1] >= a[i - 1] - a[f2[i]]) f2[i + 1] = max(f2[i + 1],i - 2);
		}
		if(f3[i]){
			if(a[i + 1] - a[i] >= a[i] - a[f3[i]]) Insert({2 * a[i - 1] - a[i - 2],i - 1});
			if(a[i + 1] - a[i - 1] >= a[i - 1] - a[i - 2]) f2[i + 1] = max(f2[i + 1],f3[i]);
		}
	}
	if(st.size() || f2[n] || f3[n]) cout << "YES\n";
	else cout << "NO\n";
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);

	int T;cin >> T;
	while(T --){
		solve();
	}

	return 0;
}
```
