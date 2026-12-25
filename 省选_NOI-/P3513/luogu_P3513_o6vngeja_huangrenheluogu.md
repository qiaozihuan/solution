[P3513](https://www.luogu.com.cn/problem/P3513)。

同谋者和后勤者两个状态，有一些关系（熟人不能都是同谋者，不是熟人不能都是后勤组），2-SAT 显然，这里就不讲了，不会的去[模板](https://www.luogu.com.cn/problem/P4782)。

感觉本题 2-SAT 好想，重点是统计方案。

接下来的重点是统计方案数，因为 2-SAT 已经帮助我们构造了一个方案，考虑调整这个方案。

下文中我用 `认识` 代表两个人为熟人，这里，`认识` 是双向的。

发现这个方案好像很难调，难道这题不可做？

观察条件：

- 后勤组任意两人都是熟人。

- 同谋者任意两人都不是熟人。

那么，后勤组里的两个人，由于必然认识，所以不能同时调到同谋者；同理，同谋者里的两个人，不能同时调到后勤者。

所以，调人只有下面两个状态：

1. 改变他的组别。

2. 将两个组别的人调换位置。

正如其他题解指出的，我们可以定义一个矛盾对数 $tag_i$，用来表示第 $i$ 个点调到另一个职位矛盾的人数。

比如说，对于一个同谋者来说，在后勤组里与他认识的人的数量就是矛盾对数。

统计两个组别的人数，如果人数满足要求，可以直接让答案 $sum$ 增加。

现在看一下第一个方案满足的条件：

- 该组别的 $s$ 需要大于 $1$，为了保证每一个组都有人。

- 该人的矛盾对数为 $0$，因为只有他调过去。

看一下第二个方案满足的条件：

- 两个人不在同一组别，不然换了没效果。

- 一个 $tag$ 为 $1$，另一个为 $0$（由于在我的程序中正反都会枚举到，所以就只判断了一个）。

解释一下上面的第二条。

$tag\le1$ 应该都好理解，应为需要改变之后没有矛盾，显然矛盾对数不能超过 $1$，否则改不了。

不妨两个人为 $i,j$，$i$ 为同谋组，$j$ 为后勤组，其余情况其实是差不多的。

如果 $i$ 认识 $j$，那么 $tag_i$ 会因为 $j$ 增加 $1$，$tag_j$ 不会因为 $i$ 增加 $1$；如果 $i$ 不认识 $j$ 同理。

因为必然 $i$ 认识 $j$，或者 $i$ 不认识 $j$，所以两个 $tag$ 不会同时为 $1$ 或者 $0$。

当 $tag_i=1,tag_j=0$ 的时候，下面说明必然可行。

$tag_j=0$ 说明了 $i$ 不认识 $j$，而且 $j$ 不认识同谋组里所有人。

因为 $i$ 不认识 $j$，所以 $tag_i\ge1$，而因为 $tag_i=1$，所以 $i$ 认识后勤组里除了 $j$ 以外的所有人。

故可交换 $i,j$。

证毕。

代码就很好写了。

如果被卡空间了，可以把邻接表换成邻接矩阵，然后用 bool 存储，这样 $280$ 多 MB 直接变成 $48$ MB（不含栈空间）。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 5005;
bool f1;
int n, m, x, cnt, idx, dfn[N << 1], low[N << 1], q[N << 1], t, to[N << 1], tem, ans[N], ccnt, tag[N], s[2];
long long sum;
bool vis[N << 1], a[N][N], b[N][N];
bool f2;
vector<int>S[N << 1];
inline void IM(){
	printf("0\n");
	exit(0);
}
inline void add(int x, int y){
	b[x][y] = 1;
}
inline void tarjan(int x){
	low[x] = dfn[x] = ++idx;
	q[++t] = x;
	vis[x] = 1;
	int val = x > n ? 0 : n;
	for(int i = 1 + val; i <= n + val; i++){
		if(!b[x][i]) continue ;
		if(!dfn[i]){
			tarjan(i);
			low[x] = min(low[x], low[i]);
		}
		else if(vis[i]) low[x] = min(low[x], dfn[i]);
	}
	if(dfn[x] == low[x]){
		cnt++;
		while(vis[x]){
			to[q[t]] = cnt;
			vis[q[t]] = 0;
			tem = q[t];
			if(tem > n) tem -= n;
			if(to[tem] == to[tem + n]) IM();
			S[cnt].push_back(q[t--]);
		}
	}
}
inline bool check(int id){
	for(auto x : S[id]){
		tem = x;
		if(tem > n) tem -= n;
		if(~ans[tem]) return 0;
	}
	return 1;
}
inline void go(int id){
	for(auto x : S[id]){
		if(x > n) ans[x - n] = 1;
		else ans[x] = 0;
		ccnt++;
	}
}
int main(){
//	printf("%.2lfMB\n", (&f2 - &f1) / 1024.0 / 1024.0);
	scanf("%d", &n);
	for(int i = 1; i <= n; i++){
		scanf("%d", &m);
		for(int j = 1; j <= m; j++){
			scanf("%d", &x);
			a[i][x] = 1;
		}
	}
	for(int i = 1; i <= n; i++){
		for(int j = i + 1; j <= n; j++){
			if(a[i][j]){
				add(i + n, j);
				add(j + n, i);
			}
			else{
				add(i, j + n);
				add(j, i + n);
			}
		}
	}
//	for(int i = 1; i <= n << 1; i++, putchar('\n')) for(int j = 1; j <= n << 1; j++) printf("%d ", b[i][j]);
	for(int i = 1; i <= n << 1; i++){
		if(!dfn[i]) tarjan(i);
	}
	memset(ans, 0xff, sizeof(ans));
	for(int i = 1; i <= cnt; i++){
		if(check(i)) go(i);
	}
	if(ccnt < n) IM();
	for(int i = 1; i <= n; i++){
		s[ans[i]]++;
		for(int j = i; j <= n; j++){
			if(ans[i] == ans[j]) continue ;
			if(ans[i]){
				if(a[i][j]) tag[j]++;
				else tag[i]++;
			}
			else{
				if(a[i][j]) tag[i]++;
				else tag[j]++;
			}
		}
	}
	if(s[0] && s[1]) sum++;
	for(int i = 1; i <= n; i++){
		if(s[ans[i]] == 1) ;
		else if(tag[i] == 0) sum++;
		for(int j = 1; j <= n; j++){
			if(ans[i] == ans[j]) continue ;
			if(tag[i] == 1 && tag[j] == 0) sum++;
		}
	}
	printf("%lld\n", sum);
	return 0;
}
```
