## COCI2011-2012#1 T6 SKAKAC

#### 算法：根号分治 状压 dp ~~数论~~

1. 首先由于 $n \leqslant 30$ 可以容易看出**状压 dp**。
   由此设计 dp 状态 $f_{i,j}$ 表示时刻为 $i$ 第 $j$ 行的压缩状态，我们可以通过滚动数组将其进一步压缩。

   $$f_{i,j}= \sum_{k=1}^nf_{i,j,k} \times 2 ^ {n-k}$$

   设现在没有时刻倍数的约束，有：

   ```cpp
   if(j-2>=1) s|= (f[i-1][j-2]<<1) | (f[i-1][j-2]>>1);
   if(j-1>=1) s|= (f[i-1][j-1]<<2) | (f[i-1][j-1]>>2);
   if(j+1<=n) s|= (f[i-1][j+1]<<2) | (f[i-1][j+1]>>2);
   if(j+2<=n) s|= (f[i-1][j+2]<<1) | (f[i-1][j+2]>>1);
   ```

2. 现在就需要考虑对于转移的约束，用 $clear_{i,j}$ 表示第 $j$ 行 在 $i$ 时刻是否被阻碍，处理该数组需要时间 $O(n ^ 2 T)$，考虑**根号分治**，$d$ 为阀值。

   - 当$a_{i,j} \le d$ 时：
     我们可以直接记录下时刻为 $j$ 的元素，在第 $i$ 行出现的状态是什么，记作 $state_{i,j}$；
   - 当$a_{i,j} > d$ 时：
     $a_{i,j}$ 在范围内的倍数较少，可以直接统计 $clear_{i,j}$ ，将贡献**或**到 $clear_{i \times k,j}$ 上；

     _参考第一篇题解，阀值 $d$ 应为 $6$ 左右，此代码将 $d$ 设为 $10$。_

3. 空间复杂度为 $O(n ^ 2 \times T)$，考虑优化空间复杂度。

   - 可将 $clear$ 数组通过**链式前向星**优化，在一定时间空间范围内实时求取；

   - 由于阀值 $d=10$，对于所有 $a_{i,j} \le 10$，可以将空间进行压缩：设特殊值 $maxl$，可以使得 $maxl \times k+j$ 时刻的 $state$与 $j$ 时刻相等；

   - 对于 $maxl$ 的计算：$maxl$ 一定使得 $maxl \times k+j$ 和 $j$ 时刻的 $state$ 值相等，故 $maxl \times k+j$ 和 $j$ 同时是对于一定取值的 $a_{i,j}$ 的倍数，对于另外取值的 $a_{i,j}$ ，二者一定都不是其倍数。可使 $maxl \times k+j \equiv j \pmod{a_{i,j}}$，$a_{i,j} \in [1,10]$，可取 $maxl$ 为 $\operatorname{lcm}(1,2,3,4,5,6,7,8,9,10)=2520$。

#### 附代码

```cpp
#include<cstdio>

using namespace std;

typedef long long LL;

const int maxn = 35;
const int maxl = 2520;
const int maxT = 1000005;

struct Tpsn{
	int x, y;
};

int det[maxn][maxn];
Tpsn next[maxn][maxn];
Tpsn fch[maxT];
LL state[maxn][maxl];
LL clear[maxn];
LL f[2][maxn];
int n, T, X, Y;
int N, P, ret;

void init()
{
	scanf("%d%d%d%d", &n, &T, &X, &Y);
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= n; j ++) scanf("%d", &det[i][j]);
}

void add_psn(int t, int x, int y)//链式前向星
{
	if (t > T) return;
	next[x][y].x = fch[t].x;
	next[x][y].y = fch[t].y;
	fch[t].x = x; fch[t].y = y;
}//对空间优化

void work()
{
	for (int i = 1; i <= n; i ++)
		for (int j = 1; j <= n; j ++)
			if (det[i][j] > 10) add_psn(0, i, j);
        //预处理 >10 的部分
	N = 0; P = 1;
	for (int i = 1; i <= n; i ++) f[N][i] = 0;
	f[N][X] |= (1 << (Y - 1));
	LL L = (1 << n) - 1;
	for (int i = 1; i <= n; i ++)
		for (int j = 0; j < maxl; j ++)
			for (int k = 1; k <= n; k ++)
				if (det[i][k] <= 10 && j % det[i][k] == 0)
					state[i][j] |= 1 << (k - 1);
        //预处理 <10 的部分
        //state[i][j]表示 第i行关于 det<=10 时刻为j+k*maxl 的压缩状态
    int cnt = 0;
	for (int t = 0; t < T; t ++){
		N ^= 1; P ^= 1;
        //滚动数组
		for (int i = 1; i <= n; i ++){
			f[N][i] = 0; clear[i] = 0;
		}
		for (int i = 1; i <= n; i ++){
			f[N][i+1] |= ((f[P][i] << 2) | (f[P][i] >> 2)) & L;
			f[N][i-1] |= ((f[P][i] << 2) | (f[P][i] >> 2)) & L;
			if (i < n) f[N][i+2] |= ((f[P][i] << 1) | (f[P][i] >> 1)) & L;
			if (i > 1) f[N][i-2] |= ((f[P][i] << 1) | (f[P][i] >> 1)) & L;
		}
            //状压状态转移
		for (Tpsn i = fch[t]; i.x != 0; ){
			Tpsn tmp = next[i.x][i.y];
			add_psn(t + det[i.x][i.y], i.x, i.y);
			i = tmp;
		}
		for (Tpsn i = fch[t+1]; i.x != 0; i = next[i.x][i.y])
			clear[i.x] |= (1 << (i.y - 1));
            //clear[i] 表示 当前时刻 第i行关于 det>10 的压缩状态
		cnt ++;
        //cnt表示 时刻对maxl 的模数
		if (cnt == maxl) cnt = 0;
		for (int i = 1; i <= n; i ++)
			f[N][i] &= clear[i] | state[i][cnt];
	}
	ret = 0;
	for (int i = 1; i <= n; i ++)
		for (int j = 0; j < n; j ++)
			if (f[N][i] & (1 << j)) ret ++;
        //统计答案
}

void print()
{
	printf("%d\n", ret);
	for (int i = 1; i <= n; i ++)
		for (int j = 0; j < n; j ++)
			if (f[N][i] & (1 << j)) printf("%d %d\n", i, j + 1);
}

int main()
{
//  freopen("skakac.in", "r", stdin);
//  freopen("skakac.out", "w", stdout);

	init();
	work();
	print();
	return 0;
}
```
