加强版跟普通版的区别就是要加一个很甜菜的优化。

~~虽然我因为刚做完愤怒的小鸟导致在普通版就用上了这个优化~~

因为最后总是要把牌出完的，所以只有顺序不同的情况可以被认为是同一种方法，这会减少很多情况。

于是我们规定每次出牌必须带上现在剩下的所有牌中的最小的那张，枚举其他的牌，这样就优化完了。

不过因为一定要出最小那张的原因，需要更多的分类讨论。假设最小的是 `3`, 那么 `3334` 和 `3444` 这两种情况是要分开讨论的。

那么模拟部分就分这几类：

单牌，也就是出的所有牌都是最小的：单，对，三，炸。

2\. 顺子：单顺子，双顺子，三顺子。

到带这里就要分类了

3.1. 最小的出一张的：`(1+4+1)`，`(1+3)`

3.2. 最小的出两张的：`(2+4+2)`，`(2+3)`，`(2+4)`

3.3. 最小的出三张的：`(3+1)`，`(3+2)`

3.4. 最小的出四张的：`(4+2+2)`，`(4+1+1)`

4\. 最小的是小王时特判一下王炸即可。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int ans;
int a[20000];
void prt () {
	for (int i = 2;i <= 16;i++) {
		cout << a[i] << ' ';
	}
	cout << endl;
	return;
}
void dfs(int d) {
//	cout << d << ' ';
//	prt();
	if (d >= ans) {
		return;
	}
	int x = 0;
	for (int i = 2;i <= 16;i++) {
		if (a[i] > 0) {
			x = i;
			break;
		}
	}
	if (x == 0) {
		ans = min(ans,d);
		return;
	}
	if (3 <= x && x <= 13) {//三顺子
		int l = 0;
		for (int i = 1;x + i - 1 <= 14;i++) {
			if (a[x + i - 1] < 3) {
				break;
			}
			l = i;
		}
		if (l < 2) {
			goto s3;
		}
		for (int j = x;j <= x + l - 1;j++) {
			a[j] -= 3;
		}
		for (int j = x + l - 1;j >= x;j--) {
			if (j - x + 1 < 2) {
				a[j] += 3;
				continue;
			}
			dfs(d + 1);
			a[j] += 3;
		}
	}
	s3:
	if (3 <= x && x <= 12) {//双顺子
		int l = 0;
		for (int i = 1;x + i - 1 <= 14;i++) {
			if (a[x + i - 1] < 2) {
				break;
			}
			l = i;
		}
		if (l < 3) {
			goto s2;
		}
		for (int j = x;j <= x + l - 1;j++) {
			a[j] -= 2;
		}
		for (int j = x + l - 1;j >= x;j--) {
			if (j - x + 1 < 3) {
				a[j] += 2;
				continue;
			}
			dfs(d + 1);
			a[j] += 2;
		}
	}
	s2:
	if (3 <= x && x <= 10) {//单顺子
		int l = 0;
		for (int i = 1;x + i - 1 <= 14;i++) {
			if (a[x + i - 1] < 1) {
				break;
			}
			l = i;
		}
		if (l < 5) {
			goto s1;
		}
		for (int j = x;j <= x + l - 1;j++) {
			a[j] -= 1;
		}
		for (int j = x + l - 1;j >= x;j--) {
			if (j - x + 1 < 5) {
				a[j] += 1;
				continue;
			}
			dfs(d + 1);
			a[j] += 1;
		}
	}
	s1:
	if (a[x] >= 1) {//1带 
		if (true) {//x=1,1+4+1
			a[x]--;
			for (int i = 2;i <= 16;i++) {
				if (a[i] < 4) {
					continue;
				}
				a[i] -= 4;
				for (int j = 2;j <= 16;j++) {
					if (i == x || j == x) {
						continue;
					}
					if (a[j] >= 1) {
						a[j]--;
						dfs(d + 1);
						a[j]++;
					}
				}
				a[i] += 4;
			}
			a[x]++;
		}
		if (true) {//x=1,1+3
			a[x]--;
			for (int i = 2;i <= 16;i++) {
				if (x == i) {
					continue;
				} 
				if (a[i] >= 3) {
					a[i] -= 3;
					dfs(d + 1);
					a[i] += 3;
				}
			}
			a[x]++;
		} 
	}
	if (a[x] >= 2) {//2带 
		if (true) {//x=2,2+4+2
			a[x] -= 2;
			for (int i = 2;i <= 16;i++) {
				if (a[i] < 4) {
					continue;
				}
				a[i] -= 4;
				for (int j = 2;j <= 16;j++) {
					if (i == x || j == x) {
						continue;
					}
					if (a[j] >= 2) {
						a[j] -= 2;
						dfs(d + 1);
						a[j] += 2;
					}
				}
				a[i] += 4;
			}
			a[x] += 2;
		}
		if (true) {//x=2,2+4
			a[x] -= 2;
			for (int i = 2;i <= 16;i++) {
				if (i == x) {
					continue;
				}
				if (a[i] >= 4) {
					a[i] -= 4;
					dfs(d + 1);
					a[i] += 4;
				}
			}
			a[x] += 2;
		}
		if (true) {//x=2,2+3
			a[x] -= 2;
			for (int i = 2;i <= 16;i++) {
				if (i == x) {
					continue;
				}
				if (a[i] >= 3) {
					a[i] -= 3;
					dfs(d + 1);
					a[i] += 3;
				}
			}
			a[x] += 2;
		}
	}
	if (a[x] >= 3) {//3带 
		if (true) {//x=3,3+2
			a[x] -= 3;
			for (int i = 2;i <= 16;i++) {
				if (i == x) {
					continue;
				}
				if (a[i] >= 2) {
					a[i] -= 2;
					dfs(d + 1);
					a[i] += 2;
				}
			}
			a[x] += 3;
		}
		if (true) {//x=3,3+1
			a[x] -= 3;
			for (int i = 2;i <= 16;i++) {
				if (i == x) {
					continue;
				}
				if (a[i] >= 1) {
					a[i] -= 1;
					dfs(d + 1);
					a[i] += 1;
				}
			}
			a[x] += 3;
		}
	}
	if (a[x] >= 4) {//4带
		if (true) {//x=4,4+2+2
			a[x] -= 4;
			for (int i = 2;i <= 16;i++) {
				if (a[i] < 2) {
					continue;
				}
				a[i] -= 2;
				for (int j = i;j <= 16;j++) {
					if (i == x || j == x) {
						continue;
					}
					if (a[j] >= 2) {
						a[j] -= 2;
						dfs(d + 1);
						a[j] += 2;
					}
				}
				a[i] += 2;
			}
			a[x] += 4;
		}
		if (true) {//x=4,4+1+1
			a[x] -= 4;
			for (int i = 2;i <= 16;i++) {
				if (a[i] < 1) {
					continue;
				}
				a[i]--;
				for (int j = i;j <= 16;j++) {
					if (i == x || j == x) {
						continue;
					}
					if (a[j] >= 1) {
						a[j]--;
						dfs(d + 1);
						a[j]++;
					}
				}
				a[i]++;
			}
			a[x] += 4;
		}
	}
	if (a[x] >= 4) {//4
		a[x] -= 4;
		dfs(d + 1);
		a[x] += 4;
	}
	if (a[x] >= 3) {//3
		a[x] -= 3;
		dfs(d + 1);
		a[x] += 3;
	}
	if (a[x] >= 2) {//2
		a[x] -= 2;
		dfs(d + 1);
		a[x] += 2;
	}
	if (a[x] >= 1) {//1
		a[x]--;
		dfs(d + 1);
		a[x]++;
	}
	if (x == 15) {//王炸 
		if (a[15] > 0 && a[16] > 0) {
			a[15]--,a[16]--;
			dfs(d + 1);
			a[15]++,a[16]++;
		}
	}
	return;
}
int t,n,x,y;
inline void mian () {
	for (int i = 1;i <= n;i++) {
		cin >> x >> y;
		if (x) {
			if (x == 1) {
				a[14]++;
			} else {
				a[x]++;
			}
		} else {
			a[14 + y]++;
		}
	}
	dfs(0);
	cout << ans << endl;
	return;
}
inline void init () {
	ans = 2147483647;
	memset(a,0,sizeof(a));
}
signed main () {
	cin >> t >> n;
	while (t--) {
		init();
		mian();
	}
	fclose(stdout);
	return 0;
}
```
