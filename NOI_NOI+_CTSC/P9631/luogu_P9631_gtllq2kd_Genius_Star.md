### 思路：

容易知道我们要使得经过操作后 Nim 和为 $0$，才可以使得后手必败。

设进行游戏的石碓是 $a$，整个所有石堆的异或和为 $S$。

设在第 $i$ 堆中取 $t$ 个棋子，则要满足 $S \oplus a_i \oplus (a_i - t) = 0$，转化得，$S \oplus a_i= a_i - t$，故 $t = a_i - S \oplus a_i$

若 $t > 0$，则是一个可行的方案；即 $a_i - S \oplus a_i > 0$，即 $a_i > S \oplus a_i$。

然后我们来仔细研究一下 $x$ 什么时候才会大于 $S \oplus x$，设 $x$ 从高到低位为 $x_1, \cdots, x_l$，$S$ 从高到低位是 $s_1, \cdots, s_l$。

现在我们来考虑 $0/1$ 值域下，显然只有 $x = 1, S = 1$ 时才会满足 $x > S \oplus x$。

故若 $x > S \oplus x$，设前面有 $k$ 位相同的，即 $x_i = s_i \oplus x_i$，则 $s_i = 0$；必须有 $x_{k + 1} = 1, s_{k + 1} = 1$。

由此可得若 $x > S \oplus x$，只需要 $x_{k + 1} = 1$ 即可，即 $S$ 的二进制为 $1$ 的最高位对应 $x$ 处也要为 $1$。

现在我们就只需要支持区间取 $\max$，求区间异或和，判断区间有多少个数二进制位第 $k$ 位是 $1$。

直接区间维护 $sum_k$ 表示第 $k$ 位是 $1$ 的数的个数和区间异或和，区间最大/严格次小值，最小值的出现词素，然后吉司机线段树就做完了。

时间复杂度均摊为 $O(N \log N \log W)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 2e5 + 10, M = 30, INF = 2e9;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, q, op, l, r, x, ans;
int a[N];
struct Infor{
	int Min, _Min, cnt;
	int sum;
	int num[M];
	Infor(){
		memset(num, 0, sizeof(num));
		Min = _Min = cnt = sum = 0; 
	}
};
struct Node{
	int l, r;
	int tag;
	Infor data;
}X[N << 2];
inline Infor merge(Infor A, Infor B){
	Infor ans;
	ans.sum = A.sum ^ B.sum;
	ans.Min = min(A.Min, B.Min);
	if(A.Min == B.Min){
		ans.cnt = A.cnt + B.cnt;
		ans._Min = min(A._Min, B._Min); 
	}
	else{
		if(A.Min == ans.Min){
			ans.cnt = A.cnt;
			ans._Min = min(A._Min, B.Min);
		}
		else{
			ans.cnt = B.cnt;
			ans._Min = min(A.Min, B._Min);
		}
	}
	for(int i = 0; i < M; ++i)
	  ans.num[i] = A.num[i] + B.num[i];
	return ans;
}
inline void pushup(int k){
	X[k].data = merge(X[k << 1].data, X[k << 1 | 1].data);
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		X[k].data.cnt = 1;
		X[k].data._Min = INF; 
		X[k].data.sum = X[k].data.Min = a[l];
		for(int i = 0; i < M; ++i)
		  X[k].data.num[i] = (a[l] >> i) & 1;
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void add(int k, int v){
	if(v <= X[k].data.Min || v <= X[k].tag)
	  return ;
	for(int i = 0; i < M; ++i)
	  if((X[k].data.Min >> i) & 1)
	    X[k].data.num[i] -= X[k].data.cnt;
	if(X[k].data.cnt & 1)
	  X[k].data.sum ^= X[k].data.Min;
	X[k].data.Min = v;
	for(int i = 0; i < M; ++i)
	  if((X[k].data.Min >> i) & 1)
	    X[k].data.num[i] += X[k].data.cnt;
	if(X[k].data.cnt & 1)
	  X[k].data.sum ^= X[k].data.Min;
	X[k].tag = v;
}
inline void push_down(int k){
	if(X[k].tag){
		add(k << 1, X[k].tag);
		add(k << 1 | 1, X[k].tag);
		X[k].tag = 0;
	}
}
inline void update(int k, int l, int r, int v){
	if(v <= X[k].data.Min)
	  return ;
	if(X[k].l == l && r == X[k].r && v < X[k].data._Min){
		add(k, v);
		return ;
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r, v);
	else if(l > mid)
	  update(k << 1 | 1, l, r, v);
	else{
		update(k << 1, l, mid, v);
		update(k << 1 | 1, mid + 1, r, v);
	}
	pushup(k);
}
inline Infor query(int k, int l, int r){
	if(X[k].l == l && r == X[k].r)
	  return X[k].data;
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  return query(k << 1, l, r);
	else if(l > mid)
	  return query(k << 1 | 1, l, r);
	else
	  return merge(query(k << 1, l, mid), query(k << 1 | 1, mid + 1, r));
}
inline int get(int x){
	for(int i = M - 1; i >= 1; --i)
	  if(x & (1 << i))
	    return i;
	return 0;
}
int main(){
	n = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	build(1, 1, n);
	while(q--){
		op = read(), l = read(), r = read(), x = read();
		if(op == 1)
		  update(1, l, r, x);
		else{
			auto now = query(1, l, r);
			int sum = now.sum ^ x;
			int t = get(sum);
			if(!sum){
				puts("0");
				continue;
			}
			write(now.num[t] + ((x >> t) & 1));
			putchar('\n');
		}
	}
	return 0;
}
```
