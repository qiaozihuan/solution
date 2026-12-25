## [P7789 [COCI2016-2017#6] Sirni](https://www.luogu.com.cn/problem/P7789)

# Solution

30pts 应该很好做，直接建所有的边，做个 Kruskal 即可。

其实，这里有许多冗余的边，等待我们去删除。

先研究一下 $\min(a\mod b,b\mod a)$ 是怎么一回事。

*	若 $a<b$，$\min(a\mod b,b\mod a)=\min(a,b\mod a)=b\mod a$。
*	若 $a=b$，$\min(a\mod b,b\mod a)=0$。
*	若 $a>b$，$\min(a\mod b,b\mod a)=\min(a\mod b,b)=a\mod b$。

因此，我们归纳出：$\min(a\mod b,b\mod a)=(\max(a,b))\mod (\min(a,b))$。

因此，我们可以先排序，然后去重。

发现 $1\le P_i\le 10^7$，时限 5 秒，思路启动于这里，难道可以 $O(m\ln m)$ 吗？对于每个 $P_i$，我们枚举它的倍数 $k$，使用二分查找除以 $P_i$ 的商也为 $k$ 的最小的 $P_{loc}$，如果存在，那么就可以加入这条边。最后用一遍 Kruskal。

这题必须吸氧！如果你用 int，但压缩路径并查集没优化，那么恭喜你，已经有 130pts 了。如果你小小优化了压缩路径并查集，但没用 int，那么恭喜你，你还是 130pts。因此，两个优化都加上去，恭喜你，你总算 AC 了！

在这里，想说一声：真的毒瘤！

# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

template<typename T>inline void read(T &x){
	x = 0; T w = 1; char ch = getchar();
	while (!isdigit(ch)){if (ch == '-')	w = -1; ch = getchar();}
	while (isdigit(ch))	x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	x *= w;
}
template<typename T>inline void write(T x){
	if (x < 0)	putchar('-'), x = ~(x - 1);
	if (x > 9)	write(x / 10);
	putchar(x % 10 ^ 48);
}

const int N = 1e5 + 5;

const int M = 1e7 + 5;

int n, a[N], ma, ans;

int fa[N], sz[N];
int getfa(int x){
	return fa[x] == x ? x : fa[x] = getfa(fa[x]);
}

struct Edge{
	int u, v, w;
};
bool operator< (Edge alp, Edge bet){
	return alp.w < bet.w;
}
vector<Edge> vec;
void add(int x){
	for (register int i = a[x]; i <= ma; i += a[x]){
		int loc = lower_bound(a + x + 1, a + n + 1, i) - a;
		if (loc <= n && a[loc] / a[x] == i / a[x])	vec.push_back((Edge){x, loc, a[loc] % a[x]});
	}
}

int main(){
//	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);

	read(n);
	for (register int i = 1; i <= n; ++i)
		read(a[i]), ma = max(ma, a[i]);
	sort(a + 1, a + n + 1);
	n = unique(a + 1, a + n + 1) - (a + 1);
	for (register int i = 1; i <= n; ++i)
		fa[i] = i, add(i);
	sort(vec.begin(), vec.end());
	for (auto e : vec){
		int x = getfa(e.u), y = getfa(e.v), w = e.w;
		if (x ^ y){
			ans += w;
			if (sz[x] < sz[y])	swap(x, y);
			fa[y] = x, sz[x] += sz[y];
		}
	}

	return write(ans), putchar('\n'), 0;
}
```
