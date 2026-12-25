首先将没有限制的边缩点，判掉 $s=t$ 的情况。

接着考虑一条边 $(x,x+1)$，限制为 $y$，给这条边定向：若 $y\leq x$，则这条边为 $x\to x+1$，否则为 $x+1\to x$。

那么显然的一组询问 $s,t$ 可行的必要条件为边 $(s,s+1),...,(t-1,t)$ 均为同向且方向均为 $s\to t$ 的方向。

那么就可以把所有点 $s$ 作为起点的情况分为三类：

- 第一类，两边的边方向都指向自己，显然对于任何询问都是 `NO`。
- 第二类，只有右边的边方向指向自己，这时候 $s$ 作为起点时答案为 `YES` 的点一定都在 $s$ 右侧，那么直接用 ST 表维护 $(s,s+1),...,(t-1,t)$ 这些边是否都为向右且限制是否都在 $[s,t)$ 之间。只有左边的边方向指向自己同理。
- 第三类，两边的边方向都不指向自己，这时候 $s$ 作为起点有可能到很多点，发现不好处理，怎么办？其实可以直接暴力向两边扩展。因为第三类点和第一类点肯定是交替出现的，所以这种点能到达的点只会在它两侧的两个第一类点之内的区间，然后就发现了任何两个第三类点所能到达的边的集合都不交（所能到达的点的集合交集也只会有第一类点），所以暴力的复杂度是线性的。


```cpp
//P4436 
#include <bits/stdc++.h>
using namespace std;

const int N = 1e6 + 10;
int n, m, p, x[N], y[N], t[N], id[N];
int fx[N], mx[20][N], mn[20][N];
int bs[N], ct[N], cl[N], cr[N];

int qmn(int l, int r){
	int k = 31 ^ __builtin_clz(r-l+1);
	return min(mn[k][l], mn[k][r-(1<<k)+1]);
}
int qmx(int l, int r){
	int k = 31 ^ __builtin_clz(r-l+1);
	return max(mx[k][l], mx[k][r-(1<<k)+1]);
}

int main(){
	scanf("%d%d%d", &n, &m, &p);
	for(int i = 1; i <= m; ++ i){
		scanf("%d%d", &x[i], &y[i]);
		t[x[i]] = 1;
	}
	int nw = 1;
	for(int i = 1; i <= n; ++ i){
		id[i] = nw;
		if(t[i]){
			++ nw;
		}
	}
	n = nw;
	for(int i = 1; i <= m; ++ i){
		x[i] = id[x[i]];
		y[i] = id[y[i]];
		if(y[i] > x[i]){
			mx[0][i] = y[i];
			mn[0][i] = -1;
		} else {
			fx[x[i]] = 1;
			mn[0][i] = y[i];
			mx[0][i] = n + 2;
		}
	}
	fx[0] = 1;
	for(int i = 1; i < 20; ++ i){
		for(int j = 1; j + (1 << i) - 1 <= n; ++ j){
			mx[i][j] = max(mx[i-1][j], mx[i-1][j+(1<<i-1)]);
			mn[i][j] = min(mn[i-1][j], mn[i-1][j+(1<<i-1)]);
		}
	}
	for(int i = 1; i <= n; ++ i){
		if((fx[i] && !fx[i-1]) || (i == 1 && fx[1] == 1) || (i == n && fx[n-1] == 0)){
			int r = i;
			while(fx[r]){
				bs[r] = i;
				++ r;
			}
			bs[r] = i;
			int l = i;
			while(!fx[l-1]){
				bs[l] = i;
				-- l;
			}
			bs[l] = i;
			
			ct[i] = 1;
			int nl = i, nr = i;
			while(true){
				bool flg = 1;
				while(nl > 1 && y[nl-1] >= nl && y[nl-1] <= nr){
					-- nl;
					flg = 0;
				}
				while(nr < n && y[nr] <= nr && y[nr] >= nl){
					++ nr;
					flg = 0;
				}
				if(flg){
					break;
				}
			}
			cl[i] = nl;
			cr[i] = nr;
		}
	}
	while(p--){
		int a, b;
		scanf("%d%d", &a, &b);
		a = id[a];
		b = id[b];
		if(a == b){
			puts("YES");
		} else if(ct[a] && cl[a] <= b && b <= cr[a]){
			puts("YES");
		} else if(b > a && qmn(a, b-1) >= a){
			puts("YES");
		} else if(b < a && qmx(b, a-1) <= a){
			puts("YES");
		} else {
			puts("NO");
		}
	}
	return 0;
}
```
