> 星稀河影转，霜重月华孤。——宋·张孝祥

[原题传送门](https://www.luogu.com.cn/problem/P8575)

一道二维偏序，但是在树上。如果是序列，那么就可以直接用用 $\text{cdq}$ 分治。那么我们考虑将树转化为一个序列。

我们可以存储 $\text{dfs}$ 序和每个节点（包含它本身）子树的大小。那么这个问题就可以转化为这样的三维偏序：

1. $\text{Red}_i\le\text{Red}_j$

2. $\text{Blue}_i\le\text{Blue}_j$

3. $\text{dfn}_j<\text{dfn}_i<\text{dfn}_j+\text{size}_j$

其中，$\text{dfn}$ 表示的是 $\text{dfs}$ 序，$\text{size}$ 表示的是子树大小。**特别注意 $\text{dfn}_i$ 不能等于 $\text{dfn}_j+\text{size}_j$，因为 $\text{size}_j$ 算上了 $j$ 这个节点，等于的话会重复算**。

然后我们跑一遍 $\text{dfs}$，求出 $\text{dfn}$ 和 $\text{size}$，再跑一遍 $\text{cdq}$ 分治，像三维偏序一样使用树状数组存 $\text{dfn}$、更新答案即可。时间复杂度 $O(n\log^2n)$。

**特别提醒：**

如果您 $80\text{pts/WA on subtask\#2,subtask\#5}$，您需要考虑 $\text{cmp}$ 的写法。例如我 $\text{cdq}$ 统计的是 **前半段对后半段贡献**，那么我的 $\text{cmp}$ 应该：

```cpp
bool cmp(node x, node y){
  if(x.red == y.red){
    if(x.blue == y.blue){
      return x.dfn > y.dfn; //而不是 x.dfn < y.dfn
    }
    return x.blue < y.blue;
  }
  return x.red < y.red;
}
```

因为如果 $j$ 是 $i$ 的祖先（$i$ 在 $j$ 的子树内），那么 $\text{dfn}_j$ 一定大于 $\text{dfn}_i$，所以如果从小到大排序，那么祖先在前面，后代在后面，只算前面对后面的贡献就算不到 $i$ 对 $j$ 的贡献。

$\text{Code:}$
```cpp
#include<bits/stdc++.h>

using namespace std;

typedef long long ll;

const int N = 2e5 + 5;

int n;

vector<int> e[N];

int red[N], blue[N], sz[N];

struct node{
	int re, bl, dfn, sz, id;
	ll ans;
} a[N];
int cnt;

struct treezu{
	ll t[N];
	void add(int pos, ll x){
		for(; pos <= n; pos += (pos & (-pos))) t[pos] += x;
	}
	ll find(int pos){
		ll ans = 0;
		for(; pos > 0; pos -= (pos & (-pos))) ans += t[pos];
		return ans;
	}
} t1; 

void dfs(int u, int fa){
	int L = e[u].size();
	int now = ++cnt;
	sz[u] = 1;
	a[now].re = red[u], a[now].bl = blue[u], a[now].dfn = now, a[now].id = u;
	for(int i = 0; i < L; ++i){
		int v = e[u][i];
		if(v == fa) continue;
		dfs(v, u);
		sz[u] += sz[v];
	}
	a[now].sz = sz[u];
	return ;
}

bool cmp1(node x, node y){
	return x.re == y.re? x.bl == y.bl? x.dfn > y.dfn: x.bl <= y.bl: x.re <= y.re;
}

bool cmp2(node x, node y){
	return x.bl == y.bl? x.dfn > y.dfn: x.bl <= y.bl;
}

bool cmp3(node x, node y){
	return x.id < y.id;
}

void cdq(int l, int r){
	if(l == r) return ;
	int mid = (l + r) >> 1;
	cdq(l, mid), cdq(mid + 1, r);
	sort(a + l, a + mid + 1, cmp2), sort(a + mid + 1, a + r + 1, cmp2);
	int i, j = l;
	for(i = mid + 1; i <= r; ++i){
		while(j <= mid && a[j].bl <= a[i].bl) t1.add(a[j++].dfn, 1);
		a[i].ans += t1.find(a[i].dfn + a[i].sz - 1) - t1.find(a[i].dfn);
	}
	for(int k = l; k < j; ++k) t1.add(a[k].dfn, -1);
	return ;
}

inline int read(){
	int x = 0, f = 1;
	char ch = getchar();
	while(ch < '0' || ch > '9'){
		if(ch == '-') f = -1;
		ch = getchar();
	}
	while(ch >= '0' && ch <= '9'){
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x*f;
}

inline void write(int x){
	if(x < 0){
		putchar('-');
		write(-x);
		return ;
	}
	if(x >= 10) write(x / 10);
	putchar(x % 10 + 48);
	return ;
}

int main(){
	n = read();
	for(int i = 2; i <= n; ++i){
		int u, v;
		u = read(), v = read();
		e[u].push_back(v), e[v].push_back(u);
	}
	for(int i = 1; i <= n; ++i){
		red[i] = read(), blue[i] = read();
	}
	dfs(1, -1);
	sort(a + 1, a + n + 1, cmp1);
	cdq(1, n);
	sort(a + 1, a + n + 1, cmp3);
	for(int i = 1; i <= n; ++i){
		if(a[i].ans) write(a[i].ans), puts("");
	}
	return 0;
}
```
