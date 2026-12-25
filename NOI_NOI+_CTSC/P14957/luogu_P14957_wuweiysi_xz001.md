谁说 bitset 不能操。

显然数据范围过大使得我们不能开下 $\frac{n^2}{64}$ 的 bitset，但我们可以对于每一维分块，从而使得空间降到 $\frac{4n\sqrt n}{64}$。

然后你非常科学的 T 在了第五个点，因为 bitset 常数非常大。

所以我们选择手写 bitset，记得不要重载运算符，直接写成员函数，因为所有的位运算都是 ```&=``` 或 ```|=```。

然后你发现你还是 T 了，第四个点跑了将近七秒，就算加上快读你还是在六秒之上，显然最后一个点是第四个点的至少两倍，似乎很难过。

然后你发现可以离线，然后你想到第一维可以不分块，直接排序后扫一遍，再给运算循环展开可以减小一些常数，你发现第四个点跑了 4.9s 左右，证明有戏，然而你还是没过。

你以为是 ```__builtin_popcountll``` 太慢了，但实测你手写一个更慢。

这时你陷入了迷茫，你发现你能发泄的目标只有循环展开，因此你乱调循环展开大小，循环展开长度设为 $2^x$，这样展开的代码 ```b[i + 3] |= x.b[i + 3]``` 之类的就可以写成 ```b[i ^ 3] |= x.b[i ^ 3]```，你发现 $x=2$ 时，也就是展开长度为四的时候你过了。

第五个点跑了 9.99s。

代码：

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 4e5 + 5;

int n, m, id[4][N];

struct node {
	int a, id;
	bool operator < (const node b) const {
		return a < b.a;
	}
};

node a[4][N], c[4][N];

const int len = N / 64 + 15;

int i, sum;

struct Bit {
	unsigned long long b[N / 64 + 15];
	
	void set() {
		memset(b, -1, sizeof(b));
		return;
	}
	
	void id (int x) {
		b[(x + 63) >> 6] |= (1ull << (x & 63));
		return;
	}
	
	void OR (Bit &x) {
		for (i = 0; (i ^ 3) < len; i += 4 ) {
			b[i] |= x.b[i];
			b[i ^ 1] |= x.b[i ^ 1];
			b[i ^ 2] |= x.b[i ^ 2];
			b[i ^ 3] |= x.b[i ^ 3];
		}
		while (i < len) b[i] |= x.b[i], ++ i;
		return;
	} 
	
	void AND (Bit &x) {
		for (i = 0; (i ^ 3) < len; i += 4 ) {
			b[i] &= x.b[i];
			b[i ^ 1] &= x.b[i ^ 1];
			b[i ^ 2] &= x.b[i ^ 2];
			b[i ^ 3] &= x.b[i ^ 3];
		}
		while (i < len) b[i] &= x.b[i], ++ i;
		return;
	}
	
	int count() {
		sum = 0;
		for (i = 0; (i ^ 3) < len; i += 4 ) {
		    sum += __builtin_popcountll(b[i]);
			sum += __builtin_popcountll(b[i ^ 1]);
			sum += __builtin_popcountll(b[i ^ 2]);
			sum += __builtin_popcountll(b[i ^ 3]);
		} 
		while (i < len) sum += __builtin_popcountll(b[i]), ++ i;
		return sum;
	}
}; 

Bit b[4][705];

int read() {
	int x = 0;
	char c = getchar();
	
	while (c < '0' || c > '9') c = getchar();
	
	while (c >= '0' && c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	
	return x;
}

struct Node {
	int a[4], id;
	bool operator < (const Node b) const {
		return a[0] < b.a[0];
	} 
}; 

Node A[N];

int ans[N];

signed main() { 
	n = read(), m = read();
	
	for (int i = 1; i <= n; ++ i )  {
		for (int j = 0; j < 4; ++ j )
	        a[j][i].a = read(), a[j][i].id = i, c[j][i].a = a[j][i].a;
	        
	    a[2][i].a = 1e9 + 1 - a[2][i].a;
	    a[3][i].a = 1e9 + 1 - a[3][i].a;
	    c[2][i].a = a[2][i].a;
	    c[3][i].a = a[3][i].a;
	}
	
	for (int j = 0; j < 4; ++ j ) {
		sort(a[j] + 1, a[j] + n + 1);
		for (int i = 1; i <= n; ++ i ) id[j][a[j][i].id] = i; 
	}
	
    const int B = sqrt(n);
	
	for (int j = 1; j < 4; ++ j )
	    for (int i = 1; i <= n; ++ i )
	        b[j][(i + B - 1) / B].id(a[j][i].id);
	    
	for (int j = 1; j < 4; ++ j )
	    for (int i = 1; i <= (n + B - 1) / B; ++ i )
	        b[j][i].OR(b[j][i - 1]);
	
	for (int i = 1; i <= m; ++ i ) {
		for (int j = 0, t; j < 4; ++ j ) {
	    	t = read();
	    	if (j > 1) t = 1e9 + 1 - t;
	    	A[i].a[j] = t;
		}
		A[i].id = i;
	}
	    
	sort(A + 1, A + m + 1);
	
	Bit now;
	
	for (int i = 1, j = 0; i <= m; ++ i ) {
		while (j + 1 <= n && a[0][j + 1].a <= A[i].a[0]) ++ j, now.id(a[0][j].id);
		
		Bit T = now;
		
		for (int j = 1; j < 4; ++ j ) {
			const int id = upper_bound(a[j] + 1, a[j] + n + 1, (node){A[i].a[j], 0}) - a[j];
			Bit t = b[j][(id - 1) / B];
			for (int k = ((id - 1) / B) * B + 1; k < id; ++ k ) t.id(a[j][k].id);
			T.AND(t);
		}
		
		ans[A[i].id] = T.count(); 
	}
	
	for (int i = 1; i <= m; ++ i ) printf("%d\n", ans[i]);
	
	return 0;
}
```
