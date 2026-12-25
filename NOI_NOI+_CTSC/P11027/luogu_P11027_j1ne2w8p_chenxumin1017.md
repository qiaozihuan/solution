对于 A 性质，没有修改操作，我们只要找到一种将人排序的策略，如果不会的请左转[加工生产调度](https://www.luogu.com.cn/problem/P1248)。

我们知道按怎样的顺序排列人，$\tt POREDAK$ 操作就只需要用一棵平衡树维护，查询时输出中序遍历即可。

这样，我们就只需要对于每次操作之后快速求答案。
回忆一下[加工生产调度](https://www.luogu.com.cn/problem/P1248)的求答案的方法，同样的，我们维护两个变量 $suma, sumb$ 表示上一个人烹饪的结束时间和上一个人用餐的结束时间。

转移就为 $sumb\leftarrow \max(sumb + b_i,suma + a_i + b_i), suma \leftarrow suma + a_i$。

写成 $(\max,+)$ 矩乘的形式：
$$
\begin{bmatrix}
suma & sumb
\end{bmatrix}
\cdot
\begin{bmatrix}
a_i & a_i + b_i\\
-\infty & b_i\\
\end{bmatrix}
= 
\begin{bmatrix}
suma' & sumb'
\end{bmatrix}
$$

直接平衡树维护即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2e5 + 5, INFF = 1e18;
int n, m, dcnt, RT;
struct matrix{
	int a[2][2];
}INF, INF2;
matrix operator*(const matrix x, const matrix y){
	matrix z = INF2;
	for(int i = 0; i < 2; i++)
		for(int j = 0; j < 2; j++)
			for(int k = 0; k < 2; k++)
				z.a[i][j] = max(z.a[i][j], x.a[i][k] + y.a[k][j]);
	return z;
}//矩乘
struct Node{
	int x, y, id, op, rank, ls, rs;
	matrix a, sum;
}tr[N * 2];
mt19937 rnd(time(0));
bool operator<(const Node x, const Node y){
	return (x.op == y.op ? (!x.op ? (x.x == y.x ? x.id < y.id : x.x < y.x) : (x.y == y.y ? x.id < y.id : x.y > y.y)) : x.op < y.op);
}//排序策略

void split(int now, Node k, int &x, int &y){
	if(now == 0){
		x = y = 0;
		return;
	}
	if(tr[now] < k){
		x = now;
		split(tr[now].rs, k, tr[now].rs, y);
	}else{
		y = now;
		split(tr[now].ls, k, x, tr[now].ls);
	}
	tr[now].sum = tr[tr[now].ls].sum * tr[now].a * tr[tr[now].rs].sum;
}
int merge(int x, int y){
	
	if(!(x && y))return x | y;
	if(tr[x].rank < tr[y].rank){
		tr[x].rs = merge(tr[x].rs, y);
		tr[x].sum = tr[tr[x].ls].sum * tr[x].a * tr[tr[x].rs].sum;
		return x;
	}
	tr[y].ls = merge(x, tr[y].ls);
	tr[y].sum = tr[tr[y].ls].sum * tr[y].a * tr[tr[y].rs].sum;
	return y;
}
void solve(int x){
	if(!x)return;
	solve(tr[x].ls);
	cout << x << ' ';
	solve(tr[x].rs);
}
signed main(){
	ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
	cin >> n >> m;
	INF2.a[0][0] = INF2.a[0][1] = INF2.a[0][2] = INF2.a[0][3] = -INFF;
	tr[0].a.a[0][0] = 0, tr[0].a.a[0][1] = -INFF;
	tr[0].a.a[1][0] = -INFF, tr[0].a.a[1][1] = 0;
	tr[0].sum = tr[0].a;
	for(int i = 1; i <= n; i++){
		cin >> tr[i].x >> tr[i].y;
		tr[i].id = i;
		tr[i].op = (tr[i].x >= tr[i].y);
		tr[i].a.a[0][0] = tr[i].x, tr[i].a.a[0][1] = tr[i].x + tr[i].y;
		tr[i].a.a[1][0] = -INFF, tr[i].a.a[1][1] = tr[i].y;
		tr[i].sum = tr[i].a;
		tr[i].rank = rnd();
		int RT1, RT2;
		split(RT, tr[i], RT1, RT2);
		RT = merge(RT1, merge(i, RT2));
	}
	matrix ans = INF * tr[RT].sum;
	cout << ans.a[0][1] << '\n';
	dcnt = n;
	string op;
	for(int i = 1, x, y; i <= m; i++){
		cin >> op;
		if(op[0] == 'D'){
			cin >> tr[++dcnt].x >> tr[dcnt].y;
			tr[dcnt].id = dcnt;
			tr[dcnt].op = (tr[dcnt].x >= tr[dcnt].y);
			tr[dcnt].a.a[0][0] = tr[dcnt].x, tr[dcnt].a.a[0][1] = tr[dcnt].x + tr[dcnt].y;
			tr[dcnt].a.a[1][0] = -INFF, tr[dcnt].a.a[1][1] = tr[dcnt].y;
			tr[dcnt].sum = tr[dcnt].a;
			tr[dcnt].rank = rnd();
			int RT1, RT2;
			split(RT, tr[dcnt], RT1, RT2);
			RT = merge(RT1, merge(dcnt, RT2));
			matrix ans = INF * tr[RT].sum;
			cout << ans.a[0][1] << '\n';
		}else if(op[0] == 'O'){
			cin >> x;
			int RT1, RT2, RT3;
			split(RT, tr[x], RT1, RT2);
			Node xx = tr[x];
			xx.id++;
			split(RT2, xx, RT2, RT3);
			RT = merge(RT1, RT3);
			matrix ans = INF * tr[RT].sum;
			cout << ans.a[0][1] << '\n';
		}else{
			solve(RT);
			solve(RT);
			cout << '\n';
		}
		matrix xx = (tr[2].a * tr[1].sum);
	}
	return 0;
}
``````
