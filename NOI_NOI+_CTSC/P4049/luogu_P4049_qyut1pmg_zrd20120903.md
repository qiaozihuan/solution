# P4049 题解

## 思路

不知道为什么，第一眼看到我的想法是高斯消元。

俩矩阵消下元，取两个矩阵剩余行的更小值。

直接开干**错误代码**：

## 23 分
```c++
#include<bits/stdc++.h>
using namespace std;
 
const int N = 510;
const double eps = 1e-25;
double aa[N][4], bb[N][4];
 
int gauss(double a[][4], int n) { 
    int r = 1;
    for (int j = 1; j <= 3; j++) {
        for (int i = r + 1; i <= n; i++) {
            if (fabs(a[i][j]) > eps) {
                double ra = a[r][j] / a[i][j];
                for (int k = 1; k <= 3; k++) { 
                    a[r][k] -= ra * a[i][k];
                }
                swap(a[r], a[i]);
            }
        }
		if (fabs(a[r][j]) > eps) {
			r++;
		}
    }
    
    int sum = 0;
    for (int i = 1; i <= n; i++) {
    	for (int j = 1; j <= 3; j++) {
    		if (a[i][j] != 0) {
    			sum ++;
    			break;
			}
		}
	}
    
    return sum;
}
 
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    
    int n, m;
    cin >> n >> m;
    for (int i = 1; i <= n; i++) {
        cin >> aa[i][1] >> aa[i][2] >> aa[i][3];
    }
    for (int i = 1; i <= m; i++) {
        cin >> bb[i][1] >> bb[i][2] >> bb[i][3];
    }
    
    int ans = min(gauss(aa, n), gauss(bb, m));
    cout << ans << "\n";
    
    return 0;
}
```

哪里错了呢？
首先没判无解。

然后这个算法并不正确，对于多个原材料混合成一个合金的方案没有判断。

在这个基础上改肯定是不可能了，考虑换算法。

然后我就直接看了题解。

真的很神奇，因为一行加起来固定值为 1，所以可以只用考虑前两个。

因为前两个满足要求那第三个肯定满足要求。

现在我们有了这样的式子：

$a$ 和 $b$ 是系数，$x$ 和 $y$ 和 $k$ 是二元组。

这非常像向量的运算，考虑到前置条件，可以发现：

$k$ 点一定在向量 $x$ 和 $y$ 张成的三角形中。

（这么理解：当 $a$ 和 $b$ 都等于 $0.5$ 时，$k$ 点在 $x$ 和 $y$ 张成的平行四边形的对角线交点上。

那么再连一条起点到交点的向量，保持 $a$ 和 $b$ 不变，新的 $k$ 就在新的对角线交点上。继续这么二分下去，发现 $k$ 一直都在一条线段上，而这条线段正好是向量 $x$ 和 $y$ 组成的三角形的第三条边。更极限的想，当 $a=1$ 时 $k$ 就正好等于 $x$，所以 $k$ 点一定在向量 $x$ 和 $y$ 张成的三角形中）。

那么原来材料的二元组就可以 $n$ 方枚举出很多向量，再枚举要制成合金的点，看看所有点在不在当前向量的左边，如果是就 $x$ 和 $y$ 连边。

最后连成一个多边形，而且所有点都在这个多边形的里面。

最后 floyd 求最小环，搞定。

## [AC](https://www.luogu.com.cn/record/241454530) 代码

```c++
#include<bits/stdc++.h>
using namespace std;
 
const int N = 510;
const double eps = 1e-20;
 
struct point {
    double x, y;
} a[N], b[N];
 
point operator+(point a, point b) {
    return {a.x + b.x, a.y + b.y};
}
 
point operator-(point a, point b) {
    return {a.x - b.x, a.y - b.y};
}
 
double operator*(point a, point b) {
    return a.x * b.y - b.x * a.y;
}
 
bool check(point a, point b, point t) {
    point p = b - a, q = t - a;
    if (p * q > eps) {
        return 1;
    }
    else if (p * q < -eps) {
        return 0;
    }
     
    double mxx = max(a.x, b.x), mxy = max(a.y, b.y);
    double mnx = min(a.x, b.x), mny = min(a.y, b.y);
    if (mnx <= t.x && t.x <= mxx && mny <= t.y && t.y <= mxy) {
        return 1;
    }
    else {
        return 0;
    }
}
 
int f[N][N];
 
int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
     
    int n, m; 
    cin >> n >> m;
     
    for (int i = 1; i <= n; i ++) {
        double t;
        cin >> a[i].x >> a[i].y >> t;
        a[i].x *= 1000; a[i].y *= 1000;
    }
     
    for (int i = 1; i <= m; i ++) {
        double t;
        cin >> b[i].x >> b[i].y >> t;
        b[i].x *= 1000; b[i].y *= 1000;
    }
     
    memset(f, 0x3f, sizeof(f));
     
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j ++) {
            bool flag = 1;
            for (int k = 1; k <= m; k ++) {
                if (!check(a[i], a[j], b[k])) {
                    flag = 0;
                    break;
                }
            }
             
            if (flag == 1) {
                f[i][j] = 1;
            }
        }
    }
     
    for (int k = 1; k <= n; k ++) {
        for (int i = 1; i <= n; i ++) {
            for (int j = 1; j <= n; j++) {
                f[i][j] = min(f[i][j], f[i][k] + f[k][j]);
            }
        }
    }
     
    int sum = f[0][0];
    for (int i = 1; i <= n; i ++) {
        sum = min(sum, f[i][i]);
    }
     
    if (sum > n) {
        cout << "-1" << "\n";
    }
    else {
        cout << sum << "\n"; 
    }
     
    return 0;
}
```

## 后记

求管理员大人通过。
