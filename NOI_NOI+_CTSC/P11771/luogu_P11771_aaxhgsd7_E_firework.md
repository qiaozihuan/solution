### 简要题意

求 $\left(\sum\limits_{1\le i<j<k\le n}f(i,j,k)\right) \bmod 2^{32}$。

其中 $f(i,j,k)=\min\limits_{s_i',s_j'\le s_z'}\{a\cdot|s_i-s_i'|+b\cdot|s_j-s_j'|+c\cdot|s_k-s_k'|\}$。$a$，$b$，$c$ 为给定常数。

### 算法一

我们发现最优的 $(s_i',s_j',s_k')$ 中一定有 $s_i'\le s_i$，$s_j'\le s_j$，$s_k'\ge s_k$，$s_i',s_j',s_k'\in\{s_i,s_j,s_k\}$，这是显然的。

于是直接对每组 $(i,j,k)$ 枚举 $(s_i',s_j',s_k')$ 所有可能的取值计算答案。

期望得分 $10$。

### 算法二

我们发现，当 $a+b\le c$ 时，让 $s_i'$ 和 $s_j'$ 同时减少 $1$ 是比让 $s_k'$ 增加 $1$ 更优的。同样当 $c\le a$ 或 $c\le b$ 时，让 $s_k'$ 增加 $1$ 是比让 $s_i'$ 或 $s_j'$ 减小 $1$ 更优的。于是我们可以令 $a\gets \min(a,c)$，$b\gets \min(b,c)$，$c\gets\min(c,a+b)$。这样可以去除一些复杂的分类讨论从而使后续的处理变的简单。

在上一步处理之后，我们可以保证有 $a\le c$，$b\le c$，$c\le a+b$。接下来分析 $f(i,j,k)$ 的计算方法。当 $s_i$ 和 $s_j$ 都小于等于 $s_k$ 时 $f(i,j,k)=0$。当 $s_i$ 和 $s_j$ 中有一个数大于 $s_k$ 时，最优的 $(s_i',s_j',s_k')$ 是 $(\min(s_i,s_k),\min(s_j,s_k),s_k)$。当 $s_i$ 和 $s_j$ 都大于 $s_k$ 时，最优的 $(s_i',s_j',s_k')$ 是 $(\min(s_i,s_j),\min(s_i,s_j),\min(s_i,s_j))$。

然后直接计算所有的 $f(i,j,k)$。

期望得分 $20$。

### 算法三

枚举 $j,k$，问题可以转化为求下标小于 $j$ 的元素中一个值域区间中的元素个数和总和，用树状数组维护。

期望得分 $40$。

### 算法四

当序列中只有不超过 $10$ 种元素时，不同的 $(s_i,s_j,s_k)$ 只有不超过 $1000$ 种，考虑计算每一种 $(s_i,s_j,s_k)$ 的出现次数。统计每个前缀和后缀中每种元素出现的次数，再枚举 $j$ 就行了。

期望得分 $20$。

### 算法五

就算有了 $f(i,j,k)$ 的计算方法之后答案依然不是很好处理，试着再转化一步。发现答案可以表示为 $a\cdot\max(s_i-\max(s_j,s_k),0)+b\cdot\max(s_j-\max(s_i,s_k),0)+c\cdot\max(\min(s_i,s_j)-s_k,0)$。三个部分结构类似，我们可以先考虑 $a\cdot\max(s_i-\max(s_j,s_k),0)$ 的和，也就是 $a\cdot(\sum\limits_{i=1}^{n-2}\sum\limits_{j=i+1}^{n-1}\sum\limits_{k=j+1}^n\max(s_i-\max(s_j,s_k),0))$ 怎么求。

我们发现上式可以表示为 $a\cdot(\sum\limits_{i=1}^{n-2}\sum\limits_{j=i+1}^n\sum\limits_{k=i+1}^n[s_k<s_j\lor(s_k=s_j\land k<j)][s_i>s_j](s_i-s_j))$，如果令 $b_{i,j}$ 为 $s_i,s_{i+1},s_{i+2},\dots,s_n$ 中所有大于 $s_i$ 的数排序后 $s_j$ 的位置，上式可以变为 $a\cdot(\sum\limits_{i=1}^{n-2}\sum\limits_{j=i+1}^n[s_i>s_j](s_i-s_j)b_{i+1,j})$。把括号拆开，就是 $a\cdot(\sum\limits_{i=1}^{n-2}(\frac{c_i(c_i-1)}{2}s_i-\sum\limits_{j=i+1}^n[s_i>s_j]s_jb_{i+1,j}))$，其中 $c_i$ 表示下标比 $i$ 大的元素中值大于 $s_i$ 的数量。

这个式子看起来很可做。考虑扫描线从后往前枚举 $i$，用一个权值线段树来维护所需信息，在 $i$ 减少 $1$ 之前把当前的 $s_i$ 加入到这个线段树里面。$c_i$ 是好求的，问题在于怎么求 $\sum\limits_{j=i+1}^n[s_i>s_j]s_jb_{i+1,j}$。我们可以在线段树上维护三个信息：当前区间的元素个数，元素总和和每个元素乘上他的排名的和。分别记作 $d$，$e$，$f$。如果合并两个节点的信息 $i$ 与 $j$ 得到 $k$，那么有 $f_k=f_i+f_j+d_i+e_j$，而 $d$ 和 $e$ 可以直接加。

问题看似解决了，但是还有一个问题，$b\cdot\max(s_j-\max(s_i,s_k),0)$ 因为 $i$ 和 $k$ 在 $j$ 的两侧，之前的方法好像不适用。但是我们可以容斥一下。用不限制 $i$ 和 $k$ 在 $j$ 的哪侧的答案（但要保证 $i<k$）减去限制 $i$ 和 $k$ 在 $j$ 的左侧的答案再减去限制 $i$ 和 $k$ 在 $j$ 的右侧的答案就是原本要求的答案。还有一个细节，为了减少权值线段树中相同权值的讨论，可以在离散化时给原本值相同的元素赋上不同的值。

时间复杂度为 $O(n\log n)$。

期望得分 $100$。

std:

```cpp
#include<bits/stdc++.h>
#define LL long long
#define Maxn 500005
#define Maxn2 1<<20
#define lc i << 1
#define rc i << 1 | 1
#define bmid int mid = (tr[i].l + tr[i].r) >> 1
#define mes(s, x) memset(s, x, sizeof(s))
using namespace std;
inline LL read(){char c;c = getchar();while(!(('0' <= c && c <= '9') || c == '-')) c = getchar();bool flag = 0;if(c == '-'){flag = 1;c = getchar();}LL tot = 0;while('0' <= c && c <= '9'){tot = 10 * tot + c - '0';c = getchar();}return flag ? -tot : tot;}
struct node{
	unsigned ls, rs, s, x;
	node operator+(const node i)const{
		return{
			ls + i.ls + s * i.x,
			rs + i.rs + x * i.s,
			s + i.s,
			x + i.x
		};
	}
	void upd(unsigned k){
		ls = rs = 0;
		s = k;
		x = 1;
	}
	void clear(){
		ls = rs = s = x = 0;
	}
} tr[Maxn2];
int k;
void upd(int x, unsigned y){
    int i;
	tr[i = (1 << k) + x - 1].upd(y);
    while(i != 1){
        i = i >> 1;
        tr[i] = tr[lc] + tr[rc];
    }
}
node getl(int x){
    int i = (1 << k) + x - 1;
    node dx = {0, 0, 0, 0};
    while(i != 1){
        if(i & 1) dx = tr[i ^ 1] + dx;
        i >>= 1;
    }
    return dx;
}
node getr(int x){
    int i = (1 << k) + x - 1;
    node dx = {0, 0, 0, 0};
    while(i != 1){
        if(!(i & 1)) dx = dx + tr[i ^ 1];
        i >>= 1;
    }
    return dx;
}
void clear(){
	for(int i = 1; i < 1 << (k + 1); i++) tr[i].clear();
}
unsigned a[Maxn], b[Maxn];
struct kid{
	unsigned x, id;
	bool operator<(const kid i)const{
		return x < i.x;
	}
} x[Maxn];
int main(){
	#ifndef ONLINE_JUDGE
		freopen("in", "r", stdin);
		freopen("out", "w", stdout);
	#endif
	unsigned n = read(), A = read(), B = read(), C = read(), ans = 0;
	A = min(A, C);
	B = min(B, C);
	C = min(A + B, C);
	for(int i = 1; i <= n; i++){
		a[i] = read();
		x[i] = {a[i], (unsigned int)i};
	}
	sort(x + 1, x + n + 1);
	for(int i = 1; i <= n; i++) b[x[i].id] = i, ans += ((i - 1) * 1llu * (i - 2) / 2 - (i - 1u) * (n - i)) * x[i].x;
	ans *= B;
	A -= B;
	k = 0;
    while(1 << k < n) k++;
    node dx;
	for(int i = 1; i <= n; i++){
		dx = getl(b[i]);
		ans -= B * ((dx.x - 1) * 1llu * dx.x / 2 * a[i] - dx.rs);
		dx = getr(b[i]);
		ans += C * (dx.ls - (dx.x - 1) * 1llu * dx.x / 2 * a[i]);
		upd(b[i], a[i]);
	}
	clear();
	for(int i = n; i >= 1; i--){
		dx = getl(b[i]);
		ans += A * ((dx.x - 1) * 1llu * dx.x / 2 * a[i] - dx.rs);
		upd(b[i], a[i]);
	}
	printf("%u", ans);
	return 0;
}
```
