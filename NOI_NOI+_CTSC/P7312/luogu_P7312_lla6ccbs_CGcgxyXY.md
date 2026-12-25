# [P7312 [COCI 2018/2019 #2] Sunčanje](https://www.luogu.com.cn/problem/P7312)
## 题意
给定第一象限的 $n$ 个矩形。  
对于每一个 $1 \le i \le n$，判断第 $i$ 个矩形是否与是否满足 $\forall i < j \le n$，第 $i$ 个矩形与第 $j$ 个矩形不交。
## Solution
$\forall i < j \le n$，第 $i$ 个矩形与第 $j$ 个矩形不交等价于 $\forall i < j \le n$，使得第 $i$ 个矩形与第 $j$ 个矩形不交的 $j$ 的数量   $cnt_i$ 为 $n-i$。

在本篇题解中，用如下方式表示一个矩形：$(x1,x2,y1,y2)$ 或 $(xl,xr,yl,yr)$

两个矩形 $(xl,xr,yl,yr)$ 与 $(xL,xR,yL,yR)$ 不交需要满足以下两个条件中的至少一个：  

1. $[xl,xr] \cap [xL,xR] = \varnothing$。
2. $[yl,yr] \cap [yL,yR] = \varnothing$。

那么根据容斥，有 $cnt_i=|\{j|i < j \le n \land [xl_j,xr_j] \cap [xl_i,xr_i] = \varnothing\}|+|\{j|i < j \le n \land [yl_j,yr_j] \cap [yl_i,yr_i] = \varnothing\}|-|\{j|i < j \le n \land [xl_j,xr_j] \cap [xl_i,xr_i] = \varnothing\ \land [yl_j,yr_j] \cap [yl_i,yr_i] = \varnothing\}|$，即 $x$ 区间不交的数量加 $y$ 区间不交的数量减 $x,y$ 区间都不交的数量。

区间 $[l,r]$ 与 $[L,R]$ 不交，等价于 $r < L \lor R < l$，对于合法的区间显然这两个条件是不会重叠的。

首先计算 $x$ 区间不交的数量。  
分类区间不交的具体情况，那么  
$|\{j|i < j \le n \land [xl_j,xr_j] \cap [xl_i,xr_i] = \varnothing\}|=|\{j|i < j \le n \land xr_j < xl_i\}|+|\{j|i < j \le n \land xr_i < xl_j\}|$。  
右边两项显然可以从后往前做二维数点，用两个 BIT 统计。

$y$ 区间不交的情况同理，从后往前做二维数点，再加上两个 BIT，可以与 $x$ 区间不交的数量同时计算。

然后是 $x,y$ 区间都不交的情况。  
同理，分类区间不交的具体情况，得到  
$|\{j|i < j \le n \land [xl_j,xr_j] \cap [xl_i,xr_i] = \varnothing\ \land [yl_j,yr_j] \cap [yl_i,yr_i] = \varnothing\}|=|\{j|i < j \le n \land xr_j < xl_i \land yr_j < yl_i\}|+|\{j|i < j \le n \land xr_j < xl_i \land yr_i < yl_j\}|+|\{j|i < j \le n \land xr_i < xl_j \land yr_j < yl_i\}|+|\{j|i < j \le n \land xr_i < xl_j \land yr_i < yl_j\}|$

四种情况都是统计三维偏序，用上前面的四个 BIT，使用 cdq 分治即可。  
不会三维偏序的可以看[模板](https://www.luogu.com.cn/problem/P3810)（不过由于没有相等条件，不需要特判，比板子简单一点）。

时间复杂度 $O(n \log^2 n)$，瓶颈在 cdq 三维偏序。  
空间复杂度 $O(n)$。

## Code
注意其实可以直接用一个函数求出四种三维偏序。

因为情况一二和情况三四的第二维限制是相同的，只需要使用两组矩形（而不是四组）。  
由于第三维的条件不同，两组矩形需要各使用两个 BIT，正好可以复用前面二维数点用的四个。

由于值域比较大，需要离散化。  
注意输入中矩形的表示方式是左下角坐标和长宽。  

由于封装的 BIT 是维护单点修改前缀和，在维护原本后缀和的时候要把坐标翻转。  
具体地说，让 $x \leftarrow tot+1-x$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N = 1e5 + 5, V = 4e5 + 5;
int n;
struct sqr {
	int x1, x2, y1, y2, id;
} s[N],c[N],d[N];
inline bool x1i(const sqr & a, const sqr & b){return a.x1 < b.x1;}//i: 升序 d: 降序，下同
inline bool x1d(const sqr & a, const sqr & b){return a.x1 > b.x1;}
inline bool x2i(const sqr & a, const sqr & b){return a.x2 < b.x2;}
inline bool x2d(const sqr & a, const sqr & b){return a.x2 > b.x2;}
int ans[N];
int val[V], tot;//值域2e9，需要离散化，每个矩形四个值，离散化后值域4n以内
inline void ins(int x){val[++tot] = x;}
inline void dc(int & x){x = lower_bound(val + 1, val + tot + 1, x) - val;}
struct BIT {//树状数组维护单点加，查询前缀和，维护后缀和需要将所有坐标翻转，x <- tot+1-x
	int t[V];
	inline void add(int p){while (p <= tot)++t[p], p += p &-p;}
	inline void del(int p){while (p <= tot)--t[p], p += p &-p;}
	inline int sum(int p){int res = 0; while (p) res += t[p], p &= p - 1; return res;}
} t1,t2,t3,t4;
void solve(int l, int r){
	if (l == r) return;
	int mid = (l + r) >> 1;
	solve(l, mid);
	solve(mid + 1, r);
	sort(c + l, c + mid + 1, x1d);//第二维限制，下同
	sort(c + mid + 1, c + r + 1, x2d);
	sort(d + l, d + mid + 1, x2i);
	sort(d + mid + 1, d + r + 1, x1i);
	int j = l, k = l;
	rep(i, mid + 1, r){//第三维限制
		while (j<= mid && c[j].x1> c[i].x2) t1.add(tot + 1 - c[j].y1), t2.add(c[j].y2), ++j;
		while (k <= mid && d[k].x2 < d[i].x1) t3.add(tot + 1 - d[k].y1), t4.add(d[k].y2), ++k;
		ans[c[i].id] -= t1.sum(tot - c[i].y2) + t2.sum(c[i].y1 - 1);
		ans[d[i].id] -= t3.sum(tot - d[i].y2) + t4.sum(d[i].y1 - 1);
	}
	rep(i, l, j - 1) t1.del(tot + 1 - c[i].y1), t2.del(c[i].y2);
	rep(i, l, k - 1) t3.del(tot + 1 - d[i].y1), t4.del(d[i].y2);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n;
	rep(i, 1, n){
		int x, y, a, b;
		cin >> x >> y >> a >> b;
		a = x + a - 1, b = y + b - 1;//将矩形表示成(xl,xr,yl,yr)形式
		s[i] = {x, a, y, b, i};
		ins(x), ins(y), ins(a), ins(b);
	}
	sort(val + 1, val + tot + 1);
	tot = unique(val + 1, val + tot + 1) - (val + 1);
	rep(i, 1, n) dc(s[i].x1), dc(s[i].x2), dc(s[i].y1), dc(s[i].y2);
	rep(i, 1, n) c[i] = d[i] = s[n + 1 - i];//逆序存进两个数组，逆序满足第一维，两个数组分别满足第二维
	solve(1, n);
	per(i, n, 1){
		ans[i] += t1.sum(s[i].x1 - 1) + t2.sum(tot - s[i].x2) + t3.sum(s[i].y1 - 1) + t4.sum(tot - s[i].y2);
		t1.add(s[i].x2), t2.add(tot + 1 - s[i].x1), t3.add(s[i].y2), t4.add(tot + 1 - s[i].y1);
	}
	rep(i, 1, n) cout << (ans[i] != n - i ?  "NE\n" :  "DA\n");
	return 0;
}
```

码量不大，跑的也很快，不卡常最大点只跑了 344ms。
