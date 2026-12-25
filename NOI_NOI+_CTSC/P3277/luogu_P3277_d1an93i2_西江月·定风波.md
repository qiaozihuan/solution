一道不错的题目，很考验想清楚问题的能力。我们要做的就是细细分讨。根据红心的情况来分类讨论。

下文分讨丢给 GPT 5.6 Sol 审核了一遍，GPT 没找出错误。如果有锅欢迎联系我。

## 分讨

### 不射中红心

下文中双倍的镖被放在最后讲。

+ $X = 1$，无解。
+ $1 < X \leq K$，$2 \mid X$，射中一个 $X$ 分即可。
+ $1 < X \leq K$，$2 \nmid X$，射中一个 $1$ 分一个 $X-1$ 分即可。
+ $K < X \leq 2K$，$2 \mid (X-K)$，射中一个 $K$ 分一个 $X-K$ 分即可。
+ $K < X < 2K$，$2 \nmid (X-K)$，射中一个 $K-1$ 分一个 $X-K+1$ 分即可。
+ $X = 2K$，射中一个 $2K$ 分即可。
+ $2K < X \leq 3K$，射中一个 $X-2K$ 分一个 $2K$ 分即可。
+ $3K < X \leq 4K$，射中一个 $X-3K$ 分一个 $K$ 分一个 $2K$ 分即可。
+ $4K < X \leq 5K$，射中一个 $X-4K$ 分两个 $2K$ 分即可。
+ $5K < X \leq 6K$，射中一个 $X-5K$ 分一个 $3K$ 分一个 $2K$ 分即可。
+ $6K < X \leq 7K$，$2 \mid X$，射中两个 $3K$ 分一个 $X-6K$ 分即可。
+ $6K < X < 7K$，$2 \nmid X$，射中一个 $3K$ 分一个 $3(K-1)$ 分一个 $X-6K+3$ 分即可。
+ $X=7K$，射中一个 $3K$ 分两个 $2K$ 分即可。
+ $7K < X \leq 8K-2$，$8K-X=3t,t \in Z$，射中一个 $3K$ 分一个 $3(K-t)$ 一个 $2K$ 分即可。
+ $7K < X \leq 8K-2$，$8K-X=3t+1,t \in Z$，射中一个 $3K$ 分一个 $3(K-t+1)$ 一个 $2(K-2)$ 分即可。
+ $7K < X \leq 8K-2$，$8K-X=3t+2,t \in Z$，射中一个 $3K$ 分一个 $3(K-t)$ 一个 $2(K-1)$ 分即可。
+ $X=8K-1$，无解。
+ $X=8K$，射中两个 $3K$ 一个 $2K$ 即可。

### 射中一个红心，得分 $M$

设 $x=X-M$。

从这部分开始，每一部分（大标题）都假设前一部分没求出合法解。

+ $x = 0$，无解。
+ $x = 1$，无解。
+ $1 < x \leq K$，$2 \mid x$，再射中一个 $x$ 分即可。
+ $1 < x \leq K$，$2 \nmid x$，再射中一个 $1$ 分一个 $x-1$ 分即可。
+ $K < x \leq 2K$，$2 \mid (x-K)$，再射中一个 $K$ 分一个 $x-K$ 分即可。
+ $K < x < 2K$，$2 \nmid (x-K)$，再射中一个 $K-1$ 分一个 $x-K+1$ 分即可。
+ $x=2K$，再射中一个 $2K$ 分即可。
+ $2K < x \leq 3K$，再射中一个 $x-2K$ 分一个 $2K$ 分即可。
+ $3K < x \leq 4K$，$2 \mid (x - K)$，再射中一个 $3K$ 分一个 $x-3K$ 分即可。
+ $3K < x \leq 4K$，$2 \nmid (x - K)$，再射中一个 $3(K-1)$ 分一个 $x-3K+3$ 分即可。
+ $4K < x \leq 5K-2$，$2 \mid (x - K)$，再射中一个 $3K$ 分一个 $x-3K$ 分即可。
+ $4K < x \leq 5K-2$，$2 \nmid (x - K)$，再射中一个 $3(K-1)$ 分一个 $x-3K+3$ 分即可。
+ $x=5K-1$，继续往下做。
+ $x=5K$，再射中一个 $3K$ 一个 $2K$ 即可。

### 射中一个红心，得分 $2M$

设 $x=X-2M$。

因为 $2M$ 已经是双倍了，只要把前面零个或一个或两个构造出来就行了。

+ $x=0$，不用放了。
+ $1 \leq x \leq K$，再放一个 $x$ 即可。
+ $K < x \leq 2K$，再放一个 $K$ 一个 $x-K$ 即可。
+ $2K < x \leq 3K$，再放一个 $2K$ 一个 $x-2K$ 即可。
+ $3K < x \leq 4K$，再放一个 $3K$ 一个 $x-3K$ 即可。
+ $4K < x \leq 5K-2$，$2 \mid (x-K)$，再放一个 $3K$ 一个 $x-3K$ 即可。
+ $4K < x \leq 5K-2$，$2 \nmid (x-K)$，再放一个 $3(K-1)$ 一个 $x-3K+3$ 即可。
+ $x = 5K-1$ 且 $3 \nmid x$，继续往下做。
+ $x = 5K-1$ 且 $3 \mid x$，再放一个 $3K$ 一个 $x-3K$ 即可。
+ $x = 5K$，再放一个 $2K$ 一个 $3K$ 即可。
+ $5K < x \leq 6K$，$3 \mid x$，再放一个 $3K$ 一个 $x-3K$ 即可。
+ $5K < x \leq 6K$，$3 \nmid x$，继续往下做。

### 射中两个红心，得分 $3M$

设 $x=X-3M$。

因为 $3M=2M+M$，$2M$ 已经是双倍了，只要前面一个合法或者前面不放就行了。合法的情况有：

+ $x=0$。
+ $1 \leq x \leq K$。
+ $K < x \leq 2K$ 且 $2 \mid x$。
+ $K < x \leq 3K$ 且 $3 \mid x$。

### 射中两个红心，得分 $4M$

设 $x=X-4M$。

因为 $4M=2M+2M$，$2M$ 已经是双倍了，只要前面一个合法或者前面不放就行了。合法的情况有：

+ $x=0$。
+ $1 \leq x \leq K$。
+ $K < x \leq 2K$ 且 $2 \mid x$。
+ $K < x \leq 3K$ 且 $3 \mid x$。

### 射中三个红心

得分只能为 $M+2M+2M$ 或者 $2M+2M+2M$。$M+M+2M$ 前面有更优的了。

## 代码

下面是代码：

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int T;
int a1, b1, c1, d1, a2, b2, c2, d2, a3, b3, c3, d3, K, M, X, cnt;
void read(){
	cin >> T;
	cin >> a1 >> b1 >> c1 >> d1 >> K;
	cin >> a2 >> b2 >> c2 >> d2 >> M;
	cin >> a3 >> b3 >> c3 >> d3 >> X;
}
void gen(){
	K = (a1 * K % d1 * K + b1 * K + c1) % d1 + 20;
	M = (a2 * M % d2 * M + b2 * M + c2) % d2 + 20;
	X = (a3 * X % d3 * X + b3 * X + c3) % d3 + 20;
}
bool pan(int K, int M, int X){
	if (X <= 8 * K - 2 || X == 8 * K)
		return 1;
	if (X == 2 * M || X == 3 * M || X == 4 * M)
		return 1;
	if (X > M){
		if (X == M + 1 || x == M)
			return 0;
		if ((X - M) <= 5 * K - 2 || (X - M) == 5 * K)
			return 1;
	}
	if (X > 2 * M){
		if ((X - 2 * M) <= 5 * K - 2 || (X - 2 * M) == 5 * K)
			return 1;
		else if ((X - 2 * M) <= 6 * K && (X - 2 * M) % 3 == 0)
			return 1;
	}
	if (X > 3 * M){
		if ((X - 3 * M) <= K)
			return 1;
		else if ((X - 3 * M) <= 2 * K && (X - 3 * M) % 2 == 0)
			return 1;
		else if ((X - 3 * M) <= 3 * K && (X - 3 * M) % 3 == 0)
			return 1;
	}
	if (X > 4 * M){
		if ((X - 4 * M) <= K)
			return 1;
		else if ((X - 4 * M) <= 2 * K && (X - 4 * M) % 2 == 0)
			return 1;
		else if ((X - 4 * M) <= 3 * K && (X - 4 * M) % 3 == 0)
			return 1;
	}
	if (X == 5 * M)
		return 1;
	if (X == 6 * M)
		return 1;
	return 0;
}
signed main(){
#ifndef ONLINE_JUDGE
	clog << unitbuf;
#endif
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	read();
	while (T--){
	//	cerr << K << " " << M << " " << X << " " << pan(K, M, X) << "\n";
		cnt += pan(K, M, X);
		gen();
	}
	cout << cnt;
	return 0;
}
```
