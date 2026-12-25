先把每一维单独看：

![](https://cdn.luogu.com.cn/upload/image_hosting/r06xlws0.png)

在没有操作前，$y$ 左边原来为 $1,2,3,4$，然后向左移动了三格，变成 $1,1,1,2$，向右移动一格，变成 $2,2,2,3$，这就有两个重要性质：
- 已经聚在一个行或列的棋子无法再通过指令分开。
- 聚集在一起的棋子只能在存在棋子的区间的两端。

那么整体移动指令就可以先分别维护 $x,y$ 坐标中有边界时棋子存在的区间（记为 $l_1,r_1$）和没有边界时棋子存在的区间（记为 $l_2,r_2$），然后：
- 若 $l_1=r_1$，说明所有的棋子都聚集在一行/一列，这样仅需考虑另一维。
- 否则，$l$ 处就聚集了 $l_1-l_2+1$ 个棋子（记为 $c_l$），$r$ 处聚集了 $r_2-r_1+1$（记为 $c_r$）。

那么询问 $1$ 再分类讨论下就做完了。

考虑询问 $2$，两个棋子能聚集当且仅当它们 $x$ 和 $y$ 分别相等，那么分类讨论：
- 若两个维度都满足 $l_1=r_1$，那么每一对都存在，答案即为 $\frac{n \times (n-1)}{2}$
- 若其中一个满足 $l_1=r_1$，那么答案就是另一个的 $\frac{c_l \times (c_l-1)}{2}+\frac{c_r \times (c_r-1)}{2}$
- 若都不满足，则说明左右聚集的棋子都不交，此时，根据**已经聚在一个行或列的棋子无法再通过指令分开**，先按照 $x$ 坐标排序，维护 $y$ 坐标每个点是否已经聚集在左端/右端，然后把左上，左下，右上，右下全部加起来，最多加 $n$ 次，也就是 $\mathcal{O}(n \log n)$

时间复杂度 $\mathcal{O}(n \log n+m \log n)$，可以通过。

:::success[参考代码]
```cpp
#include<iostream>
#include<algorithm>

using namespace std;
typedef long long ll;

const int N = 3e5 + 10;
int t, n, m, k, s1[N], s2[N]; ll ans;
int p1, p2; 
char op;

struct Line{
	ll l, r, tl, tr;
	
	void setup(){
		l = tl = 1;
		r = tr = n;
	}
	
	void op1(int x){
		tl -= x; tr -= x;
		l = max(l-x, 1ll);
		r = max(r-x, 1ll);
	}
	
	void op2(int x){
		tl += x; tr += x;
		l = min(l+x, (ll)n);
		r = min(r+x, (ll)n);
	}
} xw, yw;

struct Car{
	int x, y, id;
} a[N], b[N];

bool cmp(Car p1, Car p2){
	return p1.x < p2.x;
}

void get_lr(Line & o, int & l, int & r){
	l = o.l - o.tl + 1;
	r = o.tr - o.r + 1;
}

void upd(int x, int y, int s[N]){
	while(x <= n){
		s[x] += y;
		x += x & -x;
	}
}

int qry(int x, int s[N]){
	int res = 0;
	while(x){
		res += s[x];
		x -= x & -x;
	}
	return res;
}

inline ll calc(int x){
	return (ll)x*(x-1)/2;
}

void calc2(int xl, int xr, int yl, int yr, bool fg1, bool fg2){
	if(fg1 && fg2){
		ans = calc(n);
	}
	else if(fg1){
		ans = calc(yl) + calc(yr);
	}
	else if(fg2){
		ans = calc(xl) + calc(xr);
	}
	else{
		while(p1 < xl){
			upd(a[++p1].y, 1, s1);
		}
		while(p2 > n-xr+1){
			upd(a[--p2].y, 1, s2);
		}
		int res1 = qry(yl, s1), res2 = qry(n, s1) - qry(n-yr, s1);
		int res3 = qry(yl, s2), res4 = qry(n, s2) - qry(n-yr, s2);
		ans = calc(res1) + calc(res2) + calc(res3) + calc(res4);
	}
}

int main(){
	cin >> t;
	while(t--){
		cin >> n >> m; ans = 0; p1 = 0; p2 = n+1;
		for(int i = 1; i <= n; i++){
			cin >> a[i].x >> a[i].y;
			a[i].id = i; b[i] = a[i];
			s1[i] = s2[i] = 0;
		}
		xw.setup(); yw.setup();
		sort(a + 1, a + 1 + n, cmp);
		while(m--){
			cin >> op;
			if(op == 'U'){
				cin >> k; xw.op1(k);
			}
			if(op == 'D'){
				cin >> k; xw.op2(k);
			}
			if(op == 'L'){
				cin >> k; yw.op1(k);
			}
			if(op == 'R'){
				cin >> k; yw.op2(k);
			}
			if(op == '?'){
				cin >> k;
				int xl, xr, yl, yr;
				get_lr(xw, xl, xr);
				get_lr(yw, yl, yr);
				if(xw.l == xw.r) cout << xw.l;
				else if(b[k].x <= xl) cout << xw.l;
				else if(n-b[k].x+1 <= xr) cout << xw.r;
				else cout << xw.tl + b[k].x - 1;
				cout << ' ';
				if(yw.l == yw.r) cout << yw.l;
				else if(b[k].y <= yl) cout << yw.l;
				else if(n-b[k].y+1 <= yr) cout << yw.r;
				else cout << yw.tl + b[k].y - 1;
				cout << '\n';
			}
			if(op == '!'){
				int xl, xr, yl, yr;
				get_lr(xw, xl, xr);
				get_lr(yw, yl, yr);
				calc2(xl, xr, yl, yr, (xw.l == xw.r), (yw.l == yw.r));
				cout << ans << '\n';
			}
		}
	}
	return 0;
}
```
:::
