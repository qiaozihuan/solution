既然双指针难调，为何不用二分呢？

~~虽然二分也一样难调。~~

先按 $x$ 排序，然后枚举正方形的最靠左和最靠右的两个点。那我们就去找这个正方形能包含多少种不停的子集。

记枚举的点为 $i$ 和 $j$。

由于 $i$ 和 $j$ 之间的点 $x$ 坐标都夹在他们之间，我们可以把 $i$ 和 $j$ 之间的点的 $y$ 坐标单独拿出来。

![](https://cdn.luogu.com.cn/upload/image_hosting/fcov14gb.png)

这时，我们发现 $1$ 和 $6$ 围成的图形不一定是个正方形。

方便叙述，我们让 $x_j - x_i \ge \operatorname{abs} (y_i - y_j)$。待会交换 $x$，$y$ 坐标相当于反着做 $x_j - x_i \le \operatorname{abs} (y_i - y_j)$ 即可。

则此时，正方形的边长为 $len = x_j - x_i$，由于宽比长短，所以我们的边界可以上下调。

为了好看特意画歪了点。

![](https://cdn.luogu.com.cn/upload/image_hosting/w6s3odr2.png)

有一个 naive 的想法是，我们去找蓝色正方形(或绿色)中 $y$ 小于 $1$ 号点(或大于 $6$ 号点)的个数。意思是以这些点为正方形的下界(上界)，得到的子集肯定不一样。

但是点一定要在边界上吗？

![](https://cdn.luogu.com.cn/upload/image_hosting/nj6rgto5.png)

例如，红色的正方形能够包含 $4$ 个点，但是你把正方形向下调，也就是蓝色的正方形只包含了三个点，但是点不一定在边界上。

所以我们在求答案时，不应该把一个点作为下界，而是应该作为**最下面的点**。

由于我们在讨论上下界，左右界已经固定。于是对 $y$ 坐标分析。

假设我们已经选定当前最下面的点为 $k$。那么我们的下界是可以放在 $[y_{k  -1} + 1，y_k]$ 处的，对应的，我们的上界就放在 $[y_{k  -1} + 1 + len，y_k + len]$ 处。那么答案就是 $y$ 落在这个区间的点数。相当于就是每个点都可以作为**最上面的点**。

当然，前提是你要满足上界和下界包含你枚举的点。

有特殊情况。

记 $up = \max(y_i,y_j)$。

如果 $y_{k  -1} + 1 + len < up$，那么说明上界的最小值太小了，低于 $up$ 的点你取了，但事实上你**不该取**，而是应该从 $up$ 开始取。也就是上界取值范围的左半括号应该是 $up$。注意上界是个**区间**。

有重复的咋办？可以发现，如果有 $y_b - y_a = len$。那么在交换后枚举到 $a$ 和 $b$ 时，又会加上当前的 $i$ 和 $j$ 的贡献。由于多算了一次，最后减掉即可。

关于实现找范围内点，大部分题解用的双指针。其实没必要，时间复杂度**瓶颈在枚举端点和排序**，并不在找数上。$\operatorname{upperbound}$ 查找即可。

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;

const int N = 210;
int n;
struct node {
	int x, y;
	bool operator< (const node &b) const {
		return x < b.x;
	}
} p[N];

int a[N], cnt;
int ans, t;

void solve() {
	for(int i = 1; i <= n; i ++) {
		cnt = 0; a[0] = -INT_MAX;
		for(int j = i; j <= n; j ++) {
		 
			a[++ cnt] = p[j].y;
			if(p[j].x - p[i].x < abs(p[j].y - p[i].y)) continue;
			
			sort(a + 1, a + cnt + 1);
			
			int up = max(p[i].y, p[j].y), down = min(p[i].y, p[j].y);
			int len = p[j].x - p[i].x;
			
			for(int k = 1; k <= cnt; k ++) {
				if(a[k] > down || a[k] + len < up) continue;
				int pos1, pos2;
				if(a[k - 1] + len + 1 >= up) pos1 = upper_bound(a + 1, a + cnt + 1, a[k - 1] + len + 1) - a - 1;
				else pos1 = upper_bound(a + 1, a + cnt + 1, up) - a - 1;
				pos2 = upper_bound(a + 1, a + cnt + 1, a[k] + len) - a - 1;
				ans += pos2 - pos1 + 1;
				if(a[pos2] - a[k] == len) t ++;
			}
		}
	}
}

int main() {
	cin >> n;
	for(int i = 1; i <= n; i ++) {
		cin >> p[i].x >> p[i].y;
	}
	sort(p + 1, p + n + 1); 
	solve();
	for(int i = 1; i <= n; i ++) {
		swap(p[i].x, p[i].y);
	}
	sort(p + 1, p + n + 1); 
	solve();
	cout << ans - t / 2 + 1 << endl ;//减去重复的，加上空集
	return 0;
}
```
