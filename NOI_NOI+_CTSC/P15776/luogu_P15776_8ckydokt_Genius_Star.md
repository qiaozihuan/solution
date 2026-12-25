简单题，场切了。

### 思路：

注意到每次长度至少翻倍，于是最多 $\log m$ 轮长度就会超过 $m$，这部分直接暴力就行。

现在问题转化为，进行若干次操作，每次将序列变为 $p_1, \cdots, p_x, p_1, \cdots, p_{m - x}$，问最终的序列。

你发现每次操作是选择上一次序列的两个前缀拼起来，于是最终的序列必然由若干个初始序列的若干前缀拼成的，但是暴力模拟这个过程复杂度还是很高。

考虑倒着处理，若当前倒着处理到了第 $i$ 个操作，现在以及有若干个 $a_1, \cdots, a_k$ 表示最后序列由若干个长度为 $a_1, \cdots, a_k$ 的当前序列前缀拼成，然后添加上第 $i - 1$ 个次操作后呢？相当于 $a_j > x$ 的段都是前面段的 $p_{1 \cdots x}$ 和 $p_{1 \cdots a_j - x}$ 拼起来的：

- 即我们要支持将 $a_i > x$ 的 $a_i$ 分成 $x$ 与 $a_i - x$ 两个数。

由于 $\sum a_i = m$，每次操作会将 $\max a_i$ 减少，所以只要每次操作需要操作的 $a_i$，复杂度均摊就是对的。

于是用 `set` 或者平衡树维护下，直接暴力拿出来暴力减即可；时间复杂度为 $O(n \log n)$。

也可以使用并查集做到线性。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first


#define se second


using namespace std;
typedef long long ll;
const int N = 2e6 + 10;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
		  f = -1;
		c = getchar();	
	}
//	cerr << c << '\n';
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, q, cnt, all;
int h[N], p[N], a[N], num[N], lson[N], rson[N];
ll ask[N];
set<pair<int, int>> S;
inline void print(int u){
	if(!lson[u] && !rson[u]){
		for(int i = 1; i <= num[u]; ++i){
			write(a[i]);
			putchar((++all) == m ? '\n' : ' ');
		}
		return ;
	}
	print(lson[u]);
	print(rson[u]);
}
int main(){
	//freopen("insert.in", "r", stdin);
	//freopen("insert.out", "w", stdout);
	n = read(), m = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  h[i] = i;
	cnt = n;
	while(cnt < m){
		--q;
		ll x = read();
		for(int i = 1; i <= x; ++i)
		  p[i] = h[i];
		for(int i = 1; i <= cnt; ++i)
		  p[x + i] = h[i];
		for(int i = x + 1; i <= cnt; ++i)
		  p[cnt + i] = h[i];
		cnt <<= 1;
		for(int i = 1; i <= cnt; ++i)
		  h[i] = p[i];
	}
	for(int i = 1; i <= m; ++i){
		a[i] = h[i];
//		cerr << a[i] << ' '; 
	}
//	cerr << '\n';
	for(int i = 1; i <= q; ++i)
	  ask[i] = read();
	cnt = 0;
	num[++cnt] = m;
	S.insert({m, 1});
	for(int i = q; i >= 1; --i){
		ll x = ask[i];
		if(x >= m)
		  continue;
//		cerr << "Yes\n";
		int lst = cnt;
		while(1){
			auto it = S.lower_bound({x + 1, 0});
			if(it == S.end())
			  break;
			int p = (*it).fi, id = (*it).se;
			lson[id] = ++cnt;
			num[cnt] = x;
			rson[id] = ++cnt;
			num[cnt] = p - x;
			S.erase(it);
		}
		for(int x = lst + 1; x <= cnt; ++x)
		  S.insert({num[x], x});
//		cerr << cnt << '\n';
	}
	print(1);
	return 0;
}
```
