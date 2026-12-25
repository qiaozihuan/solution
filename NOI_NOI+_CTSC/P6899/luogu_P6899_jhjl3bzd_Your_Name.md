### 题解
设 $f_{i,j}$ 表示球到这个点的概率。

设 $g_{i,j}$ 为 $(i,j)$ 走到周围的总概率，即为四个方向不是障碍点的概率之和。

设 $cnt$ 为第一行的空格总数。

显然有以下转移：
$$
f_{i,j}=\frac{p_d}{g_{i-1,j}}f_{i-1,j}+\frac{p_u}{g_{i+1,j}}f_{i+1,j}+\frac{p_r}{g_{i,j-1}}f_{i,j-1}+\frac{p_l}{g_{i,j+1}}f_{i,j+1}+[i=1]\frac{1}{cnt}
$$

当然前提是每个点不为障碍或洞。

直接消肯定是 $O((nm)^3)$，绝对过不了。发现这个矩阵是带状矩阵，即第 $i$ 行只有第 $[i-m,i+m]$ 列有值，第 $j$ 列只有 $[j-m,j+m]$ 行有值。

考虑每次只消最近的 $m$ 行 $m$ 列，就能使复杂度变为 $O(nm^3)$ 可以通过。

但是时间复杂度是对了，空间还是 $O((nm)^2)$，怎么办呢？

一种简单的做法是直接开 $nm$ 个 `unordered_map`，但这道题会被卡。于是我们继续找性质，发现我们遍历到的所有点 $a_{i,j}$，都满足 $abs(i-j)\le m$。于是我们直接把 $a_{i,j}$ 映射到 $a_{i,j-i+m}$ 即可。空间复杂度降为 $O(nm^2)$，可以通过。当然要记得最后一列的值还要单独开个数组记录。
### AC_Code
朴素的板子跑得还挺快的。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5 + 10, M = 1e4 + 10;
int n, m, fx[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}}, cnt, d;
char c[M][21];
unordered_map<int, int> ma;
double a[N][50], ans[N], p[4], eps = 1e-10, sum[N], ff[4];
int get(int x, int y){return (x - 1) * m + y;}
int main(){
	scanf("%d%d%lf%lf", &m, &n, &p[0], &p[1], &p[2], &p[3]);
	d = n * m;
	p[0] /= 100.0, p[1] /= 100.0, p[2] /= 100.0, p[3] /= 100.0;
	ff[0] = p[1], ff[1] = p[0], ff[2] = p[3], ff[3] = p[2];
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			scanf("%c", c[i][j]);
			if(i == 1)if(c[i][j] == '.')cnt ++;
		}
	}
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			if(i == 1 && c[i][j] == '.')ans[get(i, j)]= 1.0 / (1.0 * cnt);//第一行特判
			if(c[i][j] != 'X'){
				a[get(i, j)][m] = 1;//自己的系数
				for(int k = 0; k < 4; k ++){
					int xx = i + fx[k][0], yy = j + fx[k][1];
					if(xx < 1 || xx > n || yy < 1 || yy > m || c[xx][yy] == 'X')continue;
					sum[get(i, j)] += ff[k];//能走到的概率和
				}
			}
		}
	}
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			if(c[i][j] != 'X'){
				for(int k = 0; k < 4; k ++){
					int xx = i + fx[k][0], yy = j + fx[k][1];
					if(xx < 1 || xx > n || yy < 1 || yy > m || c[xx][yy] == 'X' || c[xx][yy] == 'T')continue;
					a[get(i, j)][get(xx, yy) - get(i, j) + m] -= p[k] / sum[get(xx, yy)];//如上文转移
				}
			}
		}
	}
	for(int i = 1; i <= d; i ++){
		int t = i;
		for(int j = i + 1; j <= min(d, i + m); j ++)if(fabs(a[j][i - j + m]) > fabs(a[t][i - t + m]))t = j;//找最大
		if(fabs(a[t][i - t + m]) < eps)continue;//优化
		for(int j = i; j <= min(d, i + m); j ++)swap(a[i][j - i + m], a[t][j - t + m]);//换元
		swap(ans[i], ans[t]);
		ans[i] /= a[i][m];//最后一列单独处理
		for(int j = min(d, i + m); j >= i; j --)a[i][j - i + m] /= a[i][m];//归一
		for(int j = i + 1; j <= min(d, i + m); j ++){
			ans[j] -= a[j][i - j + m] * ans[i];
			for(int k = min(d, i + m); k >= i; k --)a[j][k - j + m] -= a[j][i - j + m] * a[i][k - i + m];//消
		}
	}
	for(int i = d; i > 1; i --)for(int j = i - 1; j >= max(1, i - m); j --)ans[j] -= a[j][i - j + m] * ans[i];//带入求值
	for(int i = 1; i <= n; i ++)for(int j = 1; j <= m; j ++)if(c[i][j] == 'T')printf("%.9lf\n", ans[get(i, j)]);
	return 0;
}
```
_完结撒花。_
