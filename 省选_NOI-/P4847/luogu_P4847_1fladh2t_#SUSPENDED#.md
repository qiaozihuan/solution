为什么第一篇题解说 Splay 1s 做不了。明明 [253 ms](https://www.luogu.com.cn/record/246667993) 过了。

## Solution
这题维护的是一堆链（序列），没有树的结构，所以 LCT 是不必要的。

初始时，我们对每一个点建立一颗平衡树，总地来说是一个森林。

对于 `M` 操作，我们合并两颗平衡树。这个操作用 Splay 和 FHQ Treap 都是简单的。

对于 `D` 操作，我们将平衡树按给定节点的排名分裂成两个。对于 Splay 实现应该容易一些，因为 FHQ 需要先求出给定点的排名在按排名分裂，有点麻烦。

对于 `Q` 操作，我们将给定区间从平衡树上拉出来。Splay 一样是简单的，用 FHQ 也可以把平衡树拆成三个。

然后好像就做完了。

## Code

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 500005
using namespace std;

int son[N][3], fa[N];
llong a[N], val[N];
int n, q;

#define get(x) (son[fa[x]][0] == x ? 0 : (son[fa[x]][1] == x ? 1 : 2))
#define pushup(x) (val[x] = val[son[x][0]]+val[son[x][1]]+a[x])

inline void rotate(int x, int k){
	int y = son[x][k];
	son[fa[x]][get(x)] = y, fa[y] = fa[x];
	son[x][k] = son[y][k^1], fa[son[y][k^1]] = x;
	son[y][k^1] = x, fa[x] = y;
	pushup(x), pushup(y);
	return;
}

inline void splay(int x, int to = 0){
	while(fa[x] != to){
		if(fa[fa[x]] == to){
			rotate(fa[x], get(x));
			return;
		}
		rotate(fa[fa[x]], get(fa[x]));
		rotate(fa[x], get(x));
	}
	return;
}

int main(){
	scanf("%d %d", &n, &q);
	for(int i = 1; i <= n; ++i)
		scanf("%lld", &a[i]);
	while(q--){
		char op[5]; int x, y;
		scanf("%s", op+1);
		if(op[1] == 'M'){
			scanf("%d %d", &x, &y);
			splay(x), splay(y);
			if(fa[x] || x == y) continue;
			while(son[y][1])
				y = son[y][1];
			splay(y);
			son[y][1] = x, fa[x] = y;
			pushup(y);
		}
		if(op[1] == 'D'){
			scanf("%d", &x);
			splay(x);
			fa[son[x][0]] = 0, son[x][0] = 0;
			pushup(x);
		}
		if(op[1] == 'Q'){
			scanf("%d %d", &x, &y);
			if(x == y){printf("%lld\n", a[x]); continue;}
			splay(x), splay(y);
			if(fa[x]){
				splay(x, y);
				printf("%lld\n", a[x]+a[y]+val[son[x][get(x)^1]]);
			}
			else puts("-1");
		}
	}
	return 0;
}

```

FHQ Treap 不想写了。
