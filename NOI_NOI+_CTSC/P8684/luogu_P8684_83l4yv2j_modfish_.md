只能说太妙了。

## 思路
考虑前缀和数组 $s_i$，观察对 $i$ 进行一次操作后，前缀和数组的变化。

对于 $s'_{i-1}$，它变成了 $s_{i-2}+a_{i-1}+a_i=s_i$。

对于 $s'_i$，它变成了 $s_{i-2}+a_{i-1}+a_i-a_i=s_{i-1}$。

对于 $s'_{i+1}$，它变成了 $s_{i-2}+a_{i-1}+a_i-a_i+a_{i+1}+a_i=s_{i+1}$。

所以，对 $i$ 进行一次操作，相当于交换 $s_{i-1}$ 和 $s_i$。

设 $s_0=0$。我们的目的变成了：对 $s_1,s_2,\dots,s_{n-1}$ 进行重排，使：

$$\max_{i=1}^n\lvert s_i-s_{i-1}\rvert$$

取到最小值。

先不妨令 $s_0\le s_n$。如果大于的话把整个前缀和数列翻转即可。

考虑 $n$ 个点 $A_0(0,s_0),A_1(1,s_1),\dots,A_n(n,s_n)$，由于 $s_0,s_n$ 不可移动，所以有四个点十分关键：$A_0,A_n,A_s,A_t$，其中 $A_s,A_t$ 表示纵坐标最小和最大的点。

很容易发现，我们希望重排完成后，这些点组成的函数在 $[0,s]$ 上单调递减，在 $[s.t]$ 上单点递增，在 $[t,n]$ 上单调递减。

感性理解一下：显然从 $A_s$ 到 $A_t$ 的过渡是必要的，那么由 $A_0$ 过渡到 $A_s$，由 $A_n$ 过渡到 $A_t$ 显然比由 $A_0$ 过渡到 $A_t$，由 $A_n$ 过渡到 $A_s$ 要优（因为 $s_0\le s_n$），而显然用单调排列的点列来过渡是最优的。

将 $A_1$ 到 $A_{n-1}$ 按纵坐标从小到大排序，考虑寻找一个点 $A_m$，使 $s_m\ge s_0$ 且 $m$ 最小。此时我们希望 $A_0,A_1,\dots,A_{m-1}$ 构成这个函数左半边的部分（即一个有最小值的单峰函数）；$A_{m+1},A_{m+2},\dots,A_n$ 构成这个函数的右半边部分（即一个有最大值的单峰函数）。

现在，这两堆该如何排列呢？

对于左边，固定 $A_m$，我们要将 $A_1,A_2,\dots,A_{m-1}$ 在 $A_0$ 和 $A_m$ 之间以合理的顺序从左、右端插入到其中，记 $l$ 为当前左段的最小纵坐标，$r$ 为当前右端的最小纵坐标。初始化 $l=s_0,r=s_m$，从 $A_{m-1}$ 到 $A_1$ 依次枚举这些点。设当前要插入 $A_x$，我们应将其插入到 $l,r$ 中较大的那边。

仍然是感性理解一下，假设你插到较小的那一边，会使得这一边的点的相邻纵坐标差中出现一个较小的值，与之相对地，之后必然会出现一个较大的值，使得答案不优；所以，我们让纵坐标差尽可能平均分布。

对于右边同理。最后所有差值取最小即可。

## 代码
```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int maxn = 3e5 + 5;

ll sum[maxn];

int main(){
	int T;
	scanf("%d", &T);
	while(T --){
		int n;
		scanf("%d", &n);
		for(int i = 1; i <= n; i ++){
			int a;
			scanf("%d", &a);
			sum[i] = sum[i - 1] + a;
		}
		sort(sum + 1, sum + n);
		if(sum[0] > sum[n]) swap(sum[0], sum[n]);
		int mid = lower_bound(sum + 1, sum + n, sum[0]) - sum;
		ll l, r, ans = 0;
		l = sum[0], r = sum[mid];
		for(int i = mid - 1; i > 0; i --){
			if(l >= r) ans = max(ans, l - sum[i]), l = sum[i];
			else ans = max(ans, r - sum[i]), r = sum[i];
		}
		ans = max(ans, abs(l - r));
		l = sum[mid], r = sum[n];
		for(int i = mid + 1; i < n; i ++){
			if(l <= r) ans = max(ans, sum[i] - l), l = sum[i];
			else ans = max(ans, sum[i] - r), r = sum[i];
		}
		ans = max(ans, abs(l - r));
		printf("%lld\n", ans);
	}
	return 0;
}
```
