## Getting Start

备战 NOIP 查漏补缺 ~~（女娲补天（开天辟地））~~ 中。

很好的哈希练手题使我的代码常数旋转。

## 题意简述

[原题链接：https://www.luogu.com.cn/problem/P10089](https://www.luogu.com.cn/problem/P10089)

给定两个长度分别为 $n,m$ 的数组 $A,B$，在两个数组中各取一段长度相等的区间逐位相加，使得到的长为 $k$ 的数组 $C$ 回文。求 $k$ 的最大值。

## 思路

因为此题在某个哈希题单里，所以上来解法就往哈希靠了（），做都做了不妨想一下为什么。

随便手模两下可以发现回文串的优秀性质：长度为 $5$ 的回文串中一定包含长度为 $3$ 的回文串，长度为 $6$ 的一定包含长度为 $4$ 的，即**分奇偶性讨论**的话，**答案具有单调性**。

题目要求回文串的最大长度，容易想到**二分两次**这个长度 $k$，一次只二分偶数的 $k$， 一次二分奇数。

问题转化为在 $O(n)$ 的时间里判断是否可以组合出长度为 $k$ 的回文数组。

首先思考如何**判断一段区间回文**，一个基础的 trick 是把数组当成字符串做哈希，正着做一遍反着做一遍，比较前后两段一正一反的哈希值是否相等，可以做到 $O(1)$ 判断。

考虑字符串哈希的还有一个重要原因是它的哈希值拥有优秀的**可加性**。举个栗子，字符串 $\texttt{1234}$ 和 $\texttt{2345}$ 的哈希值之和等于 $\texttt{3579}$ 的哈希值。完美符合题目要将两个数组加起来的操作。原理看哈希值的计算式很好理解，或者去度娘看看证明。

设 $$ha,hb$$ 为数组 $A,B$ 字符串哈希得到的数组，$h_i$ 为 $ha,hb$ 中分别取长度相等的一段相加所得的区间 $i$ 的哈希值，根据可加性，以下式子是显然的：

$$$h_i = ha_i + hb_i$$$

那么当 $ha,hb$ 相加所得的两个区间 $i, j$ 完全相同时，下面式子成立：

$$$ha_i + hb_i = ha_j + hb_j$$$

若 $i,j$ 是相邻的两段区间，把区间 $j$ 倒过来，或者将 $ha_j + hb_j$ 换成倒序处理的哈希值，代入上式即可判断区间 $i + j$ 是否回文。（$i + j$ 的 $+$ 号表示字符串拼接）

移项得：

$$$ha_i - ha_j = hb_j - hb_i$$$

很好，我们二分出区间长度 $k$ 后，对于 $A$ 数组中每一个长度为 $k$ 的区间，把它对半分（$k$ 是奇数就把中间的字符取两次），前一半求出正着的哈希值 $r1$，后一半求出倒着的哈希值 $r2$，把 $r1 - r2$ 的值丢进一个 map 或 set 里面。

然后在 $B$ 数组求出每个区间的 $r2 - r1$，查一下有没有 $A$ 数组的区间求出过一样的值，有就是可以取到这个 $k$，没有就取不到。一次 check 是 $O(n)$ 的。

二分做下去就行了，时间复杂度 $O(n \log n)$。

## 代码实现

总结一下，我们要分别维护出 $A,B$ 数组的哈希值，和 $A,B$ 数组倒序的哈希值。

然后因为单哈希的碰撞概率是很高的，这里采用双哈希，一共维护了 $8$ 个哈希数组。

于是我们快乐地敲好代码，调过样例，发现如果没加快读/用了 map/开了很多 ```long long```/取模不当，很大概率喜提 TLE。

所以用以下算是**通用的卡常小技巧**把上述问题优化掉：

- 使用快读
- 改用 unordered_map，常数不小但是好写，比 map 少了一只 $\log$，如果还是差一两百毫秒卡不过去则考虑手写 hash_map
- 多取模，使得不必要的 ```long long``` 可以改成 ```int```
- 将因为溢出不超过一个模数而取模的操作改为减去模数

这些技巧一个不少全部用上的话，该题应该能一遍过。这边最慢的点跑了 920 ms。

代码，应该，还算能看？

~~感觉讲差不多了没必要看下面这坨丑陋的实现。~~

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;

const int maxn = 1e5 + 5;

int read();
void write(int);

int n, m;
int a[maxn], b[maxn];
void input();

struct _hash{

	const int M1 = 998244353, M2 = 1e9 + 9;
	const int D1 = 233, D2 = 2333;

	int h1[maxn], h2[maxn];
	int rh1[maxn], rh2[maxn];
	int p1[maxn], p2[maxn];

	void hash_get(int* a, int n){
		p1[0] = p2[0] = 1;
		for(int i = 1; i <= n; i ++){
			p1[i] = 1ll * p1[i - 1] * D1 % M1;
			p2[i] = 1ll * p2[i - 1] * D2 % M2;
		}
		for(int i = 1; i <= n; i ++){
			h1[i] = 1ll * h1[i - 1] * D1 % M1 + a[i];
			h2[i] = 1ll * h2[i - 1] * D2 % M2 + a[i];
            h1[i] -= (h1[i] >= M1? M1: 0), h2[i] -= (h2[i] >= M2? M2: 0);
			rh1[i] = 1ll * rh1[i - 1] * D1 % M1 + a[n - i + 1];
			rh2[i] = 1ll * rh2[i - 1] * D2 % M2 + a[n - i + 1];
            rh1[i] -= (rh1[i] >= M1? M1: 0), rh2[i] -= (rh2[i] >= M2? M2: 0);
		}
	}

	pair<int, int> hash_get(int lf, int rt){
		ll v1 = h1[rt] - 1ll * h1[lf - 1] * p1[rt - lf + 1] % M1 + M1;
		ll v2 = h2[rt] - 1ll * h2[lf - 1] * p2[rt - lf + 1] % M2 + M2;
        v1 -= (v1 >= M1? M1: 0), v2 -= (v2 >= M2? M2: 0);
		return {v1, v2};
	}
	pair<int, int> rhash_get(int lf, int rt){
		ll v1 = rh1[rt] - 1ll * rh1[lf - 1] * p1[rt - lf + 1] % M1 + M1;
		ll v2 = rh2[rt] - 1ll * rh2[lf - 1] * p2[rt - lf + 1] % M2 + M2;
        v1 -= (v1 >= M1? M1: 0), v2 -= (v2 >= M2? M2: 0);
		return {v1, v2};
	}
}ha, hb;

void solve();
int check(int);

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);

	input();
	solve();
	return 0;
}

void solve(){

	ha.hash_get(a, n), hb.hash_get(b, m);

	int lf = 0, rt = min(n, m), ans = 0;
	rt = (rt & 1? rt - 1: rt);
	while(lf <= rt){
		int mid = lf + rt >> 1;
		if(mid & 1) mid -= 1;
		if(check(mid)) ans = mid, lf = mid + 2;
		else rt = mid - 2;
	}

	int res = ans;

	lf = 1, rt = min(n, m), ans = 0;
	rt = (rt & 1? rt: rt - 1);
	while(lf <= rt){
		int mid = lf + rt >> 1;
		if(!(mid & 1)) mid -= 1;
		if(check(mid)) ans = mid, lf = mid + 2;
		else rt = mid - 2;
	}

	write(max(res, ans)), puts("");

	return ;
}

int xx = 1e9;

unordered_map<long long, int> mp;

int check(int mid){

	mp.clear();

	int k = mid >> 1;

	for(int i = 1; i + mid - 1 <= n; i ++){
		int lf = i, rt = i + (mid & 1? k: k - 1);
		pair<int, int> va = ha.hash_get(lf, rt);
		lf = i + k, rt = i + mid - 1;
		lf = n - lf + 1, rt = n - rt + 1;
		swap(lf, rt);
		pair<int, int> rva = ha.rhash_get(lf, rt);
		ll v1 = va.first - rva.first + ha.M1;
		ll v2 = va.second - rva.second + ha.M2;
        v1 -= (v1 >= ha.M1? ha.M1: 0), v2 -= (v2 >= ha.M2? ha.M2: 0);
		mp[v2 * xx + v1] = 1;
	}
	for(int i = 1; i + mid - 1 <= m; i ++){
		int lf = i, rt = i + (mid & 1? k: k - 1);
		pair<int, int> vb = hb.hash_get(lf, rt);
		lf = i + k, rt = i + mid - 1;
		lf = m - lf + 1, rt = m - rt + 1;
		swap(lf, rt);
		pair<int, int> rvb = hb.rhash_get(lf, rt);
		ll v1 = rvb.first - vb.first + hb.M1;
		ll v2 = rvb.second - vb.second + hb.M2;
        v1 -= (v1 >= hb.M1? hb.M1: 0), v2 -= (v2 >= hb.M2? hb.M2: 0);
		if(mp.count(v2 * xx + v1)) return 1;
	}

	return 0;
}

void input(){

    n = read(), m = read();
	for(int i = 1; i <= n; i ++)
		a[i] = read();
	for(int i = 1; i <= m; i ++)
		b[i] = read();
	return ;
}

int read(){
	int x = 0, w = 1;
    char ch = 0;
    while(ch < '0' || ch > '9'){
        if(ch == '-') w = -1;
        ch = getchar();
    }
    while(ch >= '0' && ch <= '9'){
        x = x * 10 + (ch - '0');
        ch = getchar();
    }

    return x * w;
}
void write(int x){
	int st[35];
	int t = 0;
	while(x) st[++ t] = x % 10, x /= 10;
	while(t) putchar(st[t --] + '0');
	return ;
}
```

完结撒花。有解释不到位的地方欢迎评论区提出。
