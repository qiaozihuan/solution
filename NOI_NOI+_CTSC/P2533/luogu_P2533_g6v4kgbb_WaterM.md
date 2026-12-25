[传送门](https://www.luogu.com.cn/problem/P2533)  
题意：用一个最小的圆覆盖住 $n$ 个点，求出圆的圆心坐标和半径。  
  
本题即为最小覆盖圆问题。可采用随机增量法。作为一名 AH 的初一学生，代码里就不用直线的**一般式**了（因为我不会），老老实实用了**截距式**。截距式特判的点较多，需多加注意。  
  
## 最小覆盖圆的性质：
### 性质一：最小覆盖圆是唯一且位置确定的。
**证明：**  
若不唯一（令有两个最小覆盖圆），则所有点**一定在这两个圆相交区域中**。如果以**两圆公共弦**为直径作圆，新圆既比原来两个圆小，也包含了所有的点。所以原来两个圆**不是最小覆盖圆**（有更小的），假设不成立，所以得证。
### 性质二：若 $\odot O$ 是点 $P_1 \sim P_{n-1}$ 的最小覆盖圆，则若有一点 $P_n$ 在 $\odot O$ 外，则点 $P_1 \sim P_n$ 的最小覆盖圆 $\odot O'$ 过点 $P_n$。
易得 $\odot O$ 内含或内切于 $\odot O'$。内切时，$\odot O'$ 半径最小。此时若 $\odot O'$ 不过点 $P_n$，一定可构造一圆，在 $\odot O$ 内部且过 $P_n$。说明不过时不是最小覆盖圆。   
（自己画图理解就好，这里比较难说明，但是好理解。感觉没讲清楚）
### 性质三（最重要的一点）：最小覆盖圆一定是点集中以某两点为直径的圆或以某三点构成三角形的外接圆。（点集中只有一个点除外）
任作一圆，使得其为覆盖圆。再不断缩小（想象一下），最后只有两种情况：  
1. 圆上只有两点：可收缩至两点构成线段为圆的直径。  
2. 圆上有三点（以上）：不能再收缩，因**三点定圆**，所以为某三点形成三角形的外接圆。  
  
然后，可以开始算法了……
## 随机增量法求最小覆盖圆
### 一、算法步骤
#### 0. 初始化
`random_shuffle` 保证点排列随机，初始化圆（圆心为第 $1$ 个点，半径为 $0$）。
#### 1. 遍历每个点（第一重循环）
从 $2$ 到 $n$ 循环 $i$，循环到 $i$ 表示求解**从点 $1$ 到点 $i$ 的最小覆盖圆**。若当前点不在最小覆盖圆内，则**最小覆盖圆一定过第 $i$ 个点（性质二）**，我们再初始化圆（圆心为第 $i$ 个点，半径为 $0$），进入第二重循环。  
#### 2. 再遍历（第二重循环）
由 1. 知，最小覆盖圆过点 $i$。于是，我们从 $1$ 到 $i$ 循环 $j$。若点 $j$ 不在圆内，则**最小覆盖圆一定过第 $j$ 个点（性质二）**。圆过两点（$i$ 和 $j$），可将圆再初始化为以线段 $ij$ 为直径的圆（具体细节见代码），进入第三重循环。
#### 3. 第三次遍历（第三重循环）
由 2. 知，最小覆盖圆过点 $i,j$。于是，我们从 $1$ 到 $i$ 循环 $k$。若点 $k$ 不在圆内，则**最小覆盖圆一定过第 $k$ 个点（性质二）**。由此，我们得到了一个过点 $i,j,k$ 的圆（$i,j,k$显然不共线，否则不会进入到当前循环），直接求三角形外心（三条**中垂线**交点，求两条交点就行）就是最小覆盖圆圆心，半径是圆心到任一点距离。（求出的最小覆盖圆仅供当前循环使用，跳出循环后不满足最终的最小覆盖圆一定过某两点或某三点）  
  
由此，我们求出了最小覆盖圆。  
  
某些数学的计算方法：  
- 实数比较大小：若差的绝对值小于 $10^{-6}$，则认为相等。比大小直接比。  
- 两点距离：横差平方，纵差平方，相加开根。
- 线段的中点坐标：横平均，纵平均
- 确定过两点的直线：直接设解析式，带入解方程即可。若没有斜率，需特判。
- 求两条直线交点：直接联立解析式解坐标。
- 求线段的中垂线：先求中点，再求过其的直线（两直线垂直，斜率之积为 $-1$，设截距解方程即可），注意特判没有斜率的直线。
- 判断点在圆内/上/外：即判断点到圆心距离小于/等于/大于半径。
- 求三角形外心：任两边的中垂线交点。  
（有些能搜到的，可自行百度）  
  
代码如下（注释做得很详细）：
```cpp
#include <bits/stdc++.h>
#define inf 0x3f3f3f3f
#define Linf 0x3f3f3f3f3f3f3f3f
#define re register
const int N = 1000002;
const double eps = 1e-6;
int n;
int judge(double x, double y) {
	if(fabs(x-y) < eps) return 0;	//x = y
	if(x > y) return 1;	//x > y
	return -1;	// x > y
}

struct point {double x, y} p[N];
double dis(point A, point B) {return sqrt((A.x-B.x)*(A.x-B.x) + (A.y-B.y)*(A.y-B.y));}	//求两点距离
point mid(point A, point B) {return (point) {(A.x+B.x)/2, (A.y+B.y)/2};}	//两点所成线段的中点

struct line {double k, b; bool flag;};	//函数 y = kx + b flag表示是否有斜率，若没有，直线表示为x=b
line solve_line(point A, point B) {	//求两点确定直线的解析式
	if(judge(A.x, B.x) == 0) return (line) {0, A.x, false};	//没有斜率
	double k = (A.y-B.y) / (A.x-B.x);	//求斜率
	double b = A.y - k*A.x;	//求截距：b = y - kx
	return (line) {k, b, true};	//直线解析式
}
point cross(line l1, line l2) {	//求两条直线交点
	double x, y;
	if(l2.flag == false) std::swap(l1, l2);	//统一到l1不存在斜率，方便代码书写
	if(l1.flag == false) x = l1.b;	//若l1不存在斜率，则x直接赋值为l1.b（l1解析式为 x = l1.b）
	else x = (l2.b-l1.b) / (l1.k-l2.k);	//横坐标
	y = l2.k*x + l2.b;//一定要用l2计算，因为l1可能不存在斜率
	return (point) {x, y};
}
line f(point A, point B) {	//求线段AB的中垂线
	point C = mid(A, B);	//AB中点
	line l = solve_line(A, B);	//直线AB解析式
	if(l.flag == false) return (line) {0, C.y, true};	//平行于y轴线段的中垂线
	if(l.k == 0) return (line) {0, C.x, false};	//平行于x轴线段的中垂线
	double k = -1 / l.k;	//中垂线斜率
	double b = C.y - k*C.x;	//中垂线截距
	return (line) {k, b, true};
}

struct circle {point O; double r;} c;
circle solve_circle(point A, point B, point C) {
	point O = cross(f(A, B), f(A, C));
	double r = dis(O, A);
	return (circle) {O, r};
}
int main() {
	scanf("%d", &n);
	for(re int i = 1; i <= n; ++i)	scanf("%lf%lf", &p[i].x, &p[i].y);
	std::random_shuffle(p+1, p+n+1);//保证随机化
	
	c = (circle) {p[1], 0};	//初始化圆以p[1]为圆心，0为半径
	for(re int i = 2; i<=n; ++i)
		if(judge(dis(c.O, p[i]), c.r) == 1) {	//点p[i]在圆外
			c = {p[i], 0};	//确定圆过p[i]（性质二），初始化圆以p[i]为圆心，0为半径，进行下一重循环
			for(re int j = 1; j <= i; ++j)
				if(judge(dis(c.O, p[j]), c.r) == 1) {	//点p[j]在圆外
					c = (circle) {mid(p[i], p[j]), dis(p[i], p[j])/2};	//初始化以线段 p[i] p[j] 为直径的圆（性质三）
					for(re int k = 1; k <= j; ++k)
						if(judge(dis(c.O, p[k]), c.r) == 1) c = solve_circle(p[i], p[j], p[k]);	//点p[k]在圆外，最小覆盖圆过点p[k]（性质二），直接求三角形外接圆（性质三）
				}
		}
	printf("%.2f %.2f %.2f", c.O.x, c.O.y, c.r);
    return 0;
}
```
别直接抄。。。
