# [P4088 [USACO18FEB] Slingshot P](https://www.luogu.com.cn/problem/P4088)
## Description
数轴上有 $n$ 个弹弓，第 $i$ 个可以花费 $t_i$ 的时间从 $x_i$ 弹射到 $y_i$。  
有 $m$ 次询问，第 $i$ 次询问给出 $a_i,b_i$，询问以每单位时间一个单位长度的速度从 $a_i$ 走到 $b_i$ 的最短用时，期间最多可以使用一次弹弓。
## Solution
对于一次询问，枚举使用弹弓的情况。  
记当前询问编号为 $i$。  
如果不使用弹弓，$ans_i=|a_i-b_i|$。  
否则令使用的弹弓编号为 $j$，$ans_i=|a_i-x_j|+|b_i-y_j|+t_j$。  

因此 $ans_i=\min(|a_i-b_i|,\min_{j=1}^n|a_i-x_j|+|b_i-y_j|+t_j)$。  

可以将 $ans_i$ 初始化为 $|a_i-b_i|$，然后用 $\min_{j=1}^n|a_i-x_j|+|b_i-y_j|+t_j$ 更新 $ans_i$。  

考虑求 $\min_{j=1}^n|a_i-x_j|+|b_i-y_j|+t_j$。  

分讨拆掉绝对值，以 $a_i \ge x_j \land b_i \ge y_j$ 为例。  
此时式子变成 $\min_{x_j \le a_i \land y_j \le b_i}a_i-x_j+b_i-y_j+t_j$。  
常数拿出来，变成 $a_i+b_i+\min_{x_j \le a_i \land y_j \le b_i}-x_j-y_j+t_j$。

右边的 $\min_{x_j \le a_i \land y_j \le b_i}-x_j-y_j+t_j$ 显然可以二维数点求出来。  

离线然后用 BIT 算一下就解决了。

## Code  
绝对值部分可以看作曼哈顿距离，那么一个弹弓可以看作点 $(x_i,y_i)$，权值为 $t_i$，一个询问可以看作 $(a_i,b_i)$。  

算四次可以利用坐标旋转，不需要写四遍代码。  
由于需要将坐标为原来点的相反数的点加入，离散化时也需要加入对应坐标的相反数。  
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N = 1e5 + 5, V = 4e5 + 5, INF = 2e9 + 5;
int n, m;
int xa[N], xb[N], xx[N], xy[N], xt[N];
struct str {
	int x, y, w, id;
	bool operator < (const str & s) const{return x == s.x ? id < s.id : x < s.x;}
} a[N<<1];
int cnt;
int ans[N];
int val[V], tot;
#define rev(x) (tot+1-(x))
void ins(int x){val[++tot] = x; val[++tot] =-x;}
void dc(int & x){x = lower_bound(val + 1, val + tot + 1, x) - val;}
void pre(){
	rep(i, 1, n) ins(xy[i]);
	rep(i, 1, m) ins(xb[i]);
	sort(val + 1, val + tot + 1);
	tot = unique(val + 1, val + tot + 1) - (val + 1);
	rep(i, 1, n) dc(xy[i]);
	rep(i, 1, m) dc(xb[i]);
}
int t[V];
void upd(int p, int x){while (p <= tot) t[p] = min(t[p], x), p += p &-p;}
int qry(int p){int res = INF; while (p) res = min(res, t[p]), p &= p - 1; return res;}
void calc(int x){
	rep(i, 1, n) a[i] = {x & 1 ? xx[i] : -xx[i], x & 2 ? xy[i] : rev(xy[i]), xt[i], 0};
	rep(i, 1, m) a[n + i] = {x & 1 ? xa[i] : -xa[i], x & 2 ? xb[i] : rev(xb[i]), 0, i};
	rep(i, 1, tot) t[i] = INF;
	sort(a + 1, a + n + m + 1);
	rep(i, 1, n + m){
		if (a[i].id){int v = qry(a[i].y); if (v != INF) ans[a[i].id] = min(ans[a[i].id], a[i].x + val[a[i].y] + v);}
		else upd(a[i].y,-a[i].x - val[a[i].y] + a[i].w);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	rep(i, 1, n) cin >> xx[i] >> xy[i] >> xt[i];
	rep(i, 1, m) cin >> xa[i] >> xb[i], ans[i] = abs(xa[i] - xb[i]);
	pre();
	rep(i, 0, 3) calc(i);
	rep(i, 1, m) cout << ans[i] << '\n';
	return 0;
}
```
