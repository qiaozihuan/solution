**请注意：本题解为乱搞做法，比正解多个 log。**

首先，操作只能对一行或一列异或一个数，假设多次操作第 $i$ 行的异或和为 $a_i$，多次操作第 $i$ 列的异或和为 $b_i$，那么操作后矩阵如下所示：

$$
   B=
   \begin{pmatrix}
   a_1 \oplus b_1 & a_1 \oplus b_2 & a_1 \oplus b_3 & \cdots \\
   a_2 \oplus b_1 & a_2 \oplus b_2 & a_2 \oplus b_3 & \cdots \\
   a_3 \oplus b_1 & a_3 \oplus b_2 & a_3 \oplus b_3 & \cdots \\
   \vdots & \vdots & \vdots & \ddots
\end{pmatrix}
$$

假设我们已知 $a_1$，那么通过矩阵的第一行就可以知道 $b_1,b_2, \cdots, b_n$，已知 $b_1$，那么通过矩阵的第一列就可以知道 $a_2,a_3, \cdots, a_n$，这样，枚举 $a_1$，就可以知道 $a$ 和 $b$ 了。

接下来，考虑 $\le R_i$ 和 $\le C_j$ 的限制：
- 如果 $a_i=0$，不用操作，花费 $0$ 次。
- 如果 $a_i \le R_i$，操作 $1$ 次即可。
- 设 $x$ 为 $R_i$ 二进制最高位，那么如果 $a_i \le 2^{x+1}-1$，就可以先异或 $2^x$，再异或剩下的，显然剩下的会 $\le 2^x$，操作 $2$ 次即可。
- 否则无解。

列的限制同理，那么枚举 $a_i$，可以获得 $50$ 分，记得检查是否有解。

考虑相同的贡献有很多，于是考虑使用动态开点线段树维护每一个 $a_i$ 对应的花费，花费整理如下（其中 $x$ 为要异或的值，$y$ 为限制）：

$$
\operatorname{cost}(x,y)=
\begin{cases}
0&x=0\\
1&0<x\le y\\
2&y<x<2^{\text{highbit(y)}+1}\\
+\infty&y\ge 2^{\text{highbit(y)}+1}
\end{cases}
$$

然后设矩阵为 $d$，则 $a_i=a_1 \oplus d_{1,1} \oplus d_{i,1}$，$b_i=a_1 \oplus d_{1,i}$

可以发现都是 $a_1$ 异或一个常数的形式，就可以先实现一个函数，传入三个参数，一个是要异或的常数，一个是限制小于等于多少，最后是要增加的值，然后像这样：

```cpp
void insert_cost_mn(int x, int y, int ad){
	int s = 0; X = ad;
	for(int i = 29; i >= 0; i--){
		if(y & (1 << i)){
			if(x & (1 << i)) upd(s|(1 << i), (s+(1 << (i+1)))-1);
			else upd(s, (s+(1 << i))-1);
			if((x & (1 << i)) == 0) s |= (1 << i);
		}
		else{
			if(x & (1 << i)) s |= (1 << i);
		}
	}
	upd(x^y, x^y);
}
```

这样，就拆成了 $\log V$ 个区间，然后再分段加即可。

```cpp
insert_cost_mn(a[1][1]^a[i][1], get2(r[i]), 2);
insert_cost_mn(a[1][1]^a[i][1], r[i], -1);
upd(a[1][1]^a[i][1], a[1][1]^a[i][1]);
insert_cost_mx(a[1][1]^a[i][1], get1(r[i]));
```

时间复杂度 $\mathcal{O}(\sum nm \log^2 V)$，~~加上一些卡常技术~~，可以 498ms 极限跑过。

:::success[参考代码]
```cpp
#include<iostream>

using namespace std;

const int N = 5e4 + 10, M = 5e6 + 10, inf = 1e9, MXR = (1 << 30);
int tt, n, m, r[N], c[N], X, x, cnt, fr[N], fc[N];
int L, R, nn;

inline int read_int(){
    int x = 0; char c = getchar_unlocked(); while (!isdigit(c)) c = getchar_unlocked();
    while (isdigit(c)) x = x*10 + (c^48), c = getchar_unlocked(); return x;
}

void output_int(int x){
    if(x >= 10) output_int(x/10);
    putchar(x%10+'0');
}

struct Node{
	int lc, rc, mn, tag;
} t[M];

inline int build(){
	t[nn].lc = t[nn].rc = -1;
	t[nn].mn = t[nn].tag = 0;
	return nn++;
}

inline void chk(int & u){
	if(t[u].lc == -1) t[u].lc = build();
	if(t[u].rc == -1) t[u].rc = build();
}

inline void dn(int & u){
	if(t[u].tag){
		int ls = t[u].lc, rs = t[u].rc;
		t[ls].mn = min(t[ls].mn + t[u].tag, inf);
		t[ls].tag = min(t[ls].tag + t[u].tag, inf);
		t[rs].mn = min(t[rs].mn + t[u].tag, inf);
		t[rs].tag = min(t[rs].tag + t[u].tag, inf);
		t[u].tag = 0;
	}
}

void update(int u, int l, int r){
	if(t[u].mn == inf) return;
	if(L <= l && r <= R){
		t[u].tag = min(t[u].tag + X, inf);
		t[u].mn = min(t[u].mn + X, inf);
		return;
	}
	int mid = (l + r) >> 1;
	chk(u); dn(u);
	if(L <= mid) update(t[u].lc, l, mid);
	if(mid < R) update(t[u].rc, mid+1, r);
	t[u].mn = min(t[t[u].lc].mn, t[t[u].rc].mn);
}

inline int get1(int & x){
	return 32 - __builtin_clz(x);
}

inline int get2(int & x){
	return (1 << (32 - __builtin_clz(x)))-1;
}

void upd(int l, int r){
	L = l+1, R = r+1;
	update(0, 1, MXR);
}

void insert_cost_mn(int & x, int y, int ad){
	int s = 0; X = ad;
	for(int i = 29; i >= 0; i--){
		if(y & (1 << i)){
			if(x & (1 << i)) upd(s|(1 << i), (s+(1 << i << 1))-1);
			else upd(s, (s+(1 << i))-1);
			if((x & (1 << i)) == 0) s |= (1 << i);
		}
		else{
			if(x & (1 << i)) s |= (1 << i);
		}
	}
	upd(x^y, x^y);
}

void insert_cost_mx(int & x, int y){
	int s = 0; X = inf;
	for(int i = 29; i >= y; i--){
		if(x & (1 << i)){
			upd(s, s + (1 << i)-1);
			s |= (1 << i);
		}
		else{
			upd(s + (1 << i), s + (1 << i << 1)-1);
		}
	}
}

int main(){
	tt = read_int();
	while(tt--){
		n = read_int(); m = read_int();
		for(int i = 1; i <= n; i++) r[i] = read_int();
		for(int i = 1; i <= m; i++) c[i] = read_int();
		bool fg = 0;
		for(int i = 1; i <= m; i++) fr[i] = read_int();
		fc[1] = fr[1];
		for(int i = 2; i <= n; i++){
			fc[i] = read_int();
			for(int j = 2; j <= m; j++){
				x = read_int();
				if((fr[j]^fr[1]^fc[i]) != x) fg = 1;
			}
		}
		if(fg){
			cout << -1 << '\n';
			continue;
		}
		nn = 0; build();
		for(int i = 1; i <= n; i++){
			x = fr[1]^fc[i];
			insert_cost_mn(x, get2(r[i]), 2);
			insert_cost_mn(x, r[i], -1);
			upd(x, x);
			insert_cost_mx(x, get1(r[i]));
		}
		for(int i = 1; i <= m; i++){
			insert_cost_mn(fr[i], get2(c[i]), 2);
			insert_cost_mn(fr[i], c[i], -1);
			upd(fr[i], fr[i]);
			insert_cost_mx(fr[i], get1(c[i]));
		}
		if(t[0].mn >= 1e8){
            putchar('-');
            putchar('1');
            putchar('\n');
        }
		else{
            output_int(t[0].mn);
            putchar('\n');
        }
	}
	return 0;
}
```
:::
