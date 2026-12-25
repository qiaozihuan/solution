# [JSOI2007] 合金

## 题目描述

某公司加工一种由铁、铝、锡组成的合金。他们的工作很简单。首先进口一些铁铝锡合金原材料，不同种类的原材料中铁铝锡的比重不同。然后，将每种原材料取出一定量，经过融解、混合，得到新的合金。新的合金的铁铝锡比重为用户所需要的比重。 

现在，用户给出了 $n$ 种他们需要的合金，以及每种合金中铁铝锡的比重。公司希望能够订购最少种类的原材料，并且使用这些原材料可以加工出用户需要的所有种类的合金。

#### 数据规模与约定

对于全部的测试点，满足 $1\le m,n\le 500$，$0 \leq a_i,b_i,c_i,d_i,e_i,f_i \leq 1$，且 $a_i+b_i+c_i=1$，$d_i+e_i+f_i=1$，小数点后最多有六位数字。

## 题解
总而言之，就是让我们用已有的材料融合出需要的材料。

我们可以注意到，一种材料可以被合成，当且仅当他在已有材料围成的凸包内。

需要找最少的材料，即凸包的边最少，所以我们把所有可以作为凸包上的找出来，然后 floyd 跑一边最短路就可以得到最小环，即凸包。

找边的时候，我们只需要锚定一个方向找就可以（因为是双向边）。

#### 几个性质

已知两个向量 $\bold a,\bold b$。

**叉乘**
- $\bold a \times \bold b > 0$：$\bold a$ 向量在 $\bold b$ 向量左边
- $\bold a \times \bold b < 0$：$\bold a$ 向量在 $\bold b$ 向量右边
- $\bold a \times \bold b = 0$：$\bold a$ 向量在 $\bold b$ 向量方向相同


**点乘**
- 大于 $0$：夹角小于 $90$ 度
- 小于 $0$：夹角大于 $90$ 度

## 代码
```cpp
const int N = 1e6 + 10;
const int INF = 0x3f3f3f3f;
using namespace std;
struct node {
	double x, y, z;
} a[N], b[N];
const double eps = 1e-7;

node vet(node a, node b) {
	node c;
	c.x = a.x - b.x;
	c.y = a.y - b.y;
	return c;
}

double xmul(node a, node b) {
	return a.x * b.y - a.y * b.x;
}
double pmul(node a, node b) {
	return a.x * b.x + a.y * b.y;
}
int n, m;
int f[510][510];
int ans;
void floyd() {
	ans = 1e9;
	for(int k = 1;k<=n;k++){
		for(int i = 1;i<=n;i++){
			for(int j = 1;j<=n;j++){
				f[i][j] = min(f[i][j],f[i][k]+f[k][j]);
			}
		}
	}
	for(int i = 1;i<=n;i++) ans = min(ans,f[i][i]);
}

int main() {
	read(n, m);
	memset(f, 0x3f, sizeof f);
	for (int i = 1; i <= n; i++) {
		scanf("%lf%lf%lf",&a[i].x,&a[i].y,&a[i].z);
	}
	for (int i = 1; i <= m; i++) {
		scanf("%lf%lf%lf",&b[i].x,&b[i].y,&b[i].z);
	}
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= n; j++) {
			bool flag = 0;
			for (int k = 1; k <= m; k++) {
				double cross = (xmul(vet(a[i], b[k]), vet(a[j], b[k])));
				// 顺时针找，ij直接连，把b_k 包住 
				if (cross > eps) {
					flag = 1;
					break;
				}
				if (fabs(cross) < eps && pmul(vet(a[i], b[k]), vet(a[j], b[k])) > eps) {
					flag = 1;
					break;
				}
				//点积正负判断夹角大小。
				//判断是判断共线时点是否在线段上。

			}
			if (flag == 0) f[i][j] = 1;
		}

	}
	floyd();
	if(ans == 1e9) ans = -1;
	write(ans);

	return 0;
}

```
