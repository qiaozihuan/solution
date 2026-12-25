简单题 T2，场切了。

题目描述太复杂了这里不再简述。

## 思路

考虑最终金字塔上某个状态的某个位置一定对应初始状态的一个矩阵，具体来说，若询问 $h,x,y$ 则其实际对应到原矩阵上是一个左上角为 $(x,y)$，右下角为 $(x+h,y+h)$ 的矩阵为地基的金字塔顶。

发现塔顶为 $1$ 的方案是少的，于是可以打出 $\mathcal{O(n^32^{n^2})}$ 的暴力，发现当 $n=4$ 时其形如

```
abb?      ?bba
babb  or  bbab
bbab      babb
?bba      abb?
```

有点初见端倪了，发现次时间复杂度显然可以跑 $n = 5$，跑出来看看。

```
abb??
babb?
bbabb
?bbab
??bba
```

（另一个就是其顺时针转 90 度）发现了吗，总有一条对角线从一端穿到另一端，其外还被四根颜色不同对角线包住。

手模一下发现这种构造方案总可以保持四根对角线包住中间的对角线，于是这是对的。

实现而言，我们可以预处理出每个位置仅往左下走颜色相同的位置的最长步数，往右下走的步数，每次对于左上角和右上角分别 check 五根对角线即可吗，注意 $h=1$ 时对应一个 $2\times 2$ 的矩阵无法选出五根对角线需要特判。

时间复杂度 $\mathcal{O(n^2+q)}$，可以通过。

## code

讨厌奇怪的交互喵。

```
#include<bits/stdc++.h>
using namespace std;
const int N = 5010;
int n, q, a[N][N], lt[N][N], rt[N][N], o;
int h, x, y, ans;
int tx[5] = {0, 1, 2, 0, 0};
int ty[5] = {0, 0, 0, 1, 2};
void init(int n, vector<string> M) {
	for (int i = 0; i < n; i ++) {
		for (int j = 0; j < n; j ++) {
			char x = M[i][j];
			a[i + 1][j + 1] = x - '0';
		}
	}
	for (int i = n - 1; i >= 1; i --) {
		for (int j = 1; j <= n; j ++) {
			if (j - 1 >= 1 && a[i + 1][j - 1] == a[i][j])
				lt[i][j] = lt[i + 1][j - 1] + 1;
			if (j + 1 <= n && a[i + 1][j + 1] == a[i][j])
				rt[i][j] = rt[i + 1][j + 1] + 1;
		}
	}
    return;
}
bool query(int h, int x, int y) {
    int ans = 0;
    x ++, y ++, h ++;
    if (h == 2) {
        return a[x][y] != a[x + 1][y] && a[x][y] != a[x][y + 1] && a[x + 1][y + 1] != a[x + 1][y] && a[x + 1][y + 1] != a[x][y + 1];//特判
    } 
    
    if (rt[x][y] + 1 >= h) {//从左上至右下
        ans = 1;
        for (int i = 1; i <= 4; i ++) {
            int nx = x + tx[i], ny = y + ty[i];
            if (a[nx][ny] == a[x][y] || rt[nx][ny] + max(tx[i], ty[i]) + 1 < h) {
                ans = 0;
                break;
            }
        }
    }
    
    y = y + h - 1;
    if (lt[x][y] + 1 >= h && !ans) {//从右上至左下
        ans = 1;
        for (int i = 1; i <= 4; i ++) {
            int nx = x + tx[i], ny = y - ty[i];
            if (a[nx][ny] == a[x][y] || lt[nx][ny] + max(tx[i], ty[i]) + 1 < h) {
                ans = 0;
                break;
            }
        }
    }
    return ans;
}
```
