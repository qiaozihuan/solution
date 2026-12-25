vp 的时候唯一一个我贡献的题，当时以为是签到，做了 $78$ 分钟（

## 题意

给定四个整数 $n,a_1,a_2,a_3$，其中 $a_1+a_2+a_3=n-1$，构造一棵 $n$ 个点的树、以及一个 $1\sim n$ 的排列 $p_1,p_2,\ldots,p_n$，使得：

- 对 $k=1,2,3$，有恰好 $a_k$ 个下标 $i$ 满足 $1\le i <n$，且节点 $p_i$ 与 $p_{i+1}$ 在树上的距离恰好为 $k$。

数据范围：$8\le n\le 2\times 10^5$。

## 解法

发现 $p$ 其实跟 subway 的 $w$ 一样，没什么用，不妨令 $p_i = i$。

首先，通过一些手玩可以发现：若当前树上有形如 $i-c-d$ 的边，那么你可以放置一个与点 $i$ 距离 $1, 2$ 或 $3$ 的点：

- 若 $i$ 与 $i+1$ 的距离为 $1$，连边 $(i,i+1)$。
- 若 $i$ 与 $i+1$ 的距离为 $2$，连边 $(c,i+1)$。
- 若 $i$ 与 $i+1$ 的距离为 $3$，连边 $(d,i+1)$。

并且，形如 $i-c-d$ 的结构不会消失，这说明我们可以一直放置节点直到放完。

接下来，我们考虑对于 $a_1$ 和 $a_2$ 分类讨论：

$a_1 \ge 2$ 的情况：显然我们可以连出一条长度至少为 $3$ 的链。

$a_1 = 1$ 的情况：

- $a_2 \ge 1$ 时，考虑连边 $(1,3),(1,2)$，此时 $c=1, d=2$。
- $a_2 = 0$ 时，这说明只有 $1$ 和 $3$ 可以放置，考虑到 $n \ge 8$，连边 $(1,2),(2,5),(1,4),(1,6),(6,3)$，此时 $c=1,d=2$。

$a_1 = 0$ 的情况：

- $a_2 = n-1$ 时，这说明我们每次只能走偶数步，而树是二分图，我们只能走到其中一侧的节点。因此该情况无解。
- $2 \le a_2 \lt n-1$ 时，连边 $(3,1),(1,4),(4,2)$。
- $a_2 = 1$ 时，这说明 $a_3 \ge 6$，连边 $(1,4),(1,6),(1,7),(7,3),(7,5),(5,2)$。
- $a_2 = 0$ 时，这说明 $a_3 \ge 7$，连边 $(1,4),(4,7),(1,6),(1,8),(8,3),(8,5),(5,2)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/pxne2sbf.webp)

图中先从左到右，再从上到下，依次为以上 7 种情况的示意图。

于是我们就把所有的情况分讨完了。代码好写。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, a1, a2, a3, idx;

void solve(int p, int q){
	while (a2--)	printf("%d %d\n", ++idx, p);
	while (a3--){
		printf("%d %d\n", ++idx, q);
		swap(p, q);
	}
}

void mian(){
	scanf("%d%d%d%d", &n, &a1, &a2, &a3);
	
	// output tree
	if (a1>1){
		for (int i=1; i<=a1; i++)	printf("%d %d\n", i, i+1);
		idx=a1+1;
		solve(a1, a1-1);
	}
	else if (a1==1){
		if (a2>0){
			printf("1 2\n1 3\n");
			a2--; idx=3;
			solve(1, 2);
		}
		else{
			printf("1 2\n2 5\n1 4\n1 6\n6 3\n");
			a3-=4; idx=6;
			solve(1, 2);
		}
	}
	else{
		if (a2==n-1){
			puts("-1");
			return ;
		}
		if (a2>=2){
			printf("1 4\n4 2\n1 3\n");
			a2-=2, a3-=1;
			idx=4;
			solve(1, 3);
		}
		else if (a2==1){
			printf("1 4\n1 6\n1 7\n7 3\n7 5\n5 2\n");
			a2-=1; a3-=5;
			idx=7;
			solve(1, 6);
		}
		else{
			printf("1 6\n1 4\n4 7\n1 8\n8 3\n8 5\n5 2\n");
			a3-=7; idx=8;
			solve(1, 6);
		}
	}
	
	// output p
	for (int i=1; i<=n; i++)	printf("%d ", i);
	puts("");
}

int main(){
	int T;
	scanf("%d", &T);
	while (T--){
		mian();
		idx=0;
	}
	return 0;
}

```
