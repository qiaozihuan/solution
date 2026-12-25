本题解说明了 $O(N^2)$ 与 $O(N \log N)$ 做法，与后面做法的证明。

### 思路：

显然，最大四边形的四条边一定在凸包上（可以使用反证法证明）。

且发现本题数据范围很小，支持 $n^2$ 的做法，于是我们考虑枚举这个四边形的两个要素。

由于要算面积，所以枚举对角线得到的信息是最多的，以这个对角线为底，只需要找这条线上分距离这条线最大的点和下方距离这条线最远的点。

诶，这不就是旋转卡壳板子吗？设枚举的对角线为 $i, j$，那么要找的两个点 $a, b$ 就是这条线的对踵点，在 $j$ 逆时针变化时，$a, b$ 同样也是逆时针变化的；注意这里向量 $a, b$ 在向量 $ij$ 上方向是不同的，所以正负换一下或者向量取反一下。

本文使用 Andrew 算法求凸包，时间复杂度为 $O(N^2)$。

需要注意细节~~虽然这个细节洛谷不需要就是了~~：

- 若凸包大小为 $2$，说明这些点都在一条直线上，无法构造出面积非 $0$ 的四边形。

- 凸包大小为 $3$，这些点在一个三角形内，此时最大的四边形面积是一个凹四边形，即选择凸包上的三个点和内部的一个点，面积是凸包三角形减去内部该点和三组边之间组成三角形面积最小值；于是我们枚举内部这个点就可以了。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e3 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
db ans;
int n;
int stk[N];
class Point{
public:
	db x, y;
	inline Point(db _x = 0, db _y = 0){
		x = _x;
		y = _y;
	}
	inline bool operator<(const Point&rhs)const{
		if(x == rhs.x)
		  return y < rhs.y;
		return x < rhs.x;
	}
	inline void Read(){
		scanf("%lf%lf", &x, &y);
	}
	inline bool operator==(const Point &rhs)const{
		return (x == rhs.x) && (y == rhs.y);
	}
	inline Point operator-(const Point &rhs)const{
		return {x - rhs.x, y - rhs.y};
	}
	inline Point operator+(const Point &rhs)const{
		return {x + rhs.x, y + rhs.y};
	}
	inline friend Point rotate(Point a, db theta){
		db coss = cos(theta), sinn = sin(theta);
//		cerr << coss << ' ' << sinn << ' ' << theta << ;
		return {a.x * coss - a.y * sinn, a.x * sinn + a.y * coss};
	}
	inline friend db dis(Point a, Point b){
		return sqrt((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y));
	}
	inline friend db dot(Point a, Point b){
		return a.x * b.x + a.y * b.y;
	}	
	inline friend db cross(Point a, Point b){
		return a.x * b.y - a.y * b.x;
	}	
	inline friend db cross(Point a, Point b, Point c){
		return cross(c - a, b - a);
	}
	inline friend bool check(Point a, Point b, Point c){
		if(!cross(a, b, c) && c.x >= min(a.x, b.x) && c.x <= max(a.x, b.x) && c.y >= min(a.y, b.y) && c.y <= max(a.y, b.y))
		  return 1;
		return 0;
	}
}A[N];
inline int Andrew(Point a[], int n){
	int top = 0;
	sort(a + 1, a + n + 1);
	for(int i = 1; i <= n; ++i){
		while(top > 1 && cross(a[stk[top - 1]], a[stk[top]], a[i]) <= 0)
		  --top;
		stk[++top] = i;
	}
	int lst = top;
	for(int i = n - 1; i >= 1; --i){
		while(top > lst && cross(a[stk[top - 1]], a[stk[top]], a[i]) <= 0)
		  --top;
		stk[++top] = i;		
	}
	return top - 1;
}
bool End;
signed main(){
	n = read();
	for(int i = 1; i <= n; ++i)
	  A[i].Read();
	int len = Andrew(A, n);
	if(len == 2 || n < 4){
		puts("0");
		return 0;
	}
	if(len == 3){
		db now = 0, all = 1e18;
		now = fabs(cross(A[stk[1]], A[stk[2]], A[stk[3]]));
		for(int i = 1; i <= n; ++i){
			if(i == stk[1] || i == stk[2] || i == stk[3])
			  continue;
			all = min({all, fabs(cross(A[i], A[stk[1]], A[stk[2]])), fabs(cross(A[i], A[stk[2]], A[stk[3]])), fabs(cross(A[i], A[stk[3]], A[stk[1]]))});
		}
		printf("%.3lf\n", (now - all) / 2.0);
		return 0;
	}
	for(int i = 1; i <= len; ++i){
		int a = i, b = i + 1;
		for(int j = i + 1; j <= len; ++j){
			while(cross(A[stk[j]], A[stk[i]], A[stk[a]]) < cross(A[stk[j]], A[stk[i]], A[stk[a + 1]]))
			  a = a % len + 1;
			while(cross(A[stk[i]], A[stk[j]], A[stk[b]]) < cross(A[stk[i]], A[stk[j]], A[stk[b + 1]]))
			  b = b % len + 1;
			ans = max(ans, cross(A[stk[j]], A[stk[i]], A[stk[a]]) + cross(A[stk[i]], A[stk[j]], A[stk[b]]));
		}
	}
	printf("%.3lf\n", ans / 2.0);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```

### 优化：

这就结束了吗？

本题题解区里有提到“这个四边形的对角线一定是对踵点”，然后就可以做到 $O(N \log N)$，但是没有给出证明。

证明也是容易的，上面我们已经可以通过一条对角线 $ij$ 算出使得面积最大的另外一条对角线 $ab$，且这个对角线上的两个点肯定是对踵点；此时用同样的方法计算确定对角线 $ab$ 后使得面积最大的对角线 $cd$，这个 $cd$ 也是对踵点；由前面提到最优性可以得到 $S_{acbd} \ge S_{iajb}$，得证。

于是我们枚举 $i$，其对踵点 $j$ 是单调的，同时 $a, b$ 也是单调的。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define add(x, y) ((x + y >= mod) ? (x + y - mod) : (x + y))
#define dec(x, y) ((x - y < 0) ? (x - y + mod) : (x - y))
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e3 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
db ans;
int n;
int stk[N];
class Point{
public:
	db x, y;
	inline Point(db _x = 0, db _y = 0){
		x = _x;
		y = _y;
	}
	inline bool operator<(const Point&rhs)const{
		if(x == rhs.x)
		  return y < rhs.y;
		return x < rhs.x;
	}
	inline void Read(){
		scanf("%lf%lf", &x, &y);
	}
	inline bool operator==(const Point &rhs)const{
		return (x == rhs.x) && (y == rhs.y);
	}
	inline Point operator-(const Point &rhs)const{
		return {x - rhs.x, y - rhs.y};
	}
	inline Point operator+(const Point &rhs)const{
		return {x + rhs.x, y + rhs.y};
	}
	inline friend Point rotate(Point a, db theta){
		db coss = cos(theta), sinn = sin(theta);
//		cerr << coss << ' ' << sinn << ' ' << theta << ;
		return {a.x * coss - a.y * sinn, a.x * sinn + a.y * coss};
	}
	inline friend db dis(Point a, Point b){
		return sqrt((a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y));
	}
	inline friend db dot(Point a, Point b){
		return a.x * b.x + a.y * b.y;
	}	
	inline friend db cross(Point a, Point b){
		return a.x * b.y - a.y * b.x;
	}	
	inline friend db cross(Point a, Point b, Point c){
		return cross(c - a, b - a);
	}
	inline friend bool check(Point a, Point b, Point c){
		if(!cross(a, b, c) && c.x >= min(a.x, b.x) && c.x <= max(a.x, b.x) && c.y >= min(a.y, b.y) && c.y <= max(a.y, b.y))
		  return 1;
		return 0;
	}
}A[N];
inline int Andrew(Point a[], int n){
	int top = 0;
	sort(a + 1, a + n + 1);
	for(int i = 1; i <= n; ++i){
		while(top > 1 && cross(a[stk[top - 1]], a[stk[top]], a[i]) <= 0)
		  --top;
		stk[++top] = i;
	}
	int lst = top;
	for(int i = n - 1; i >= 1; --i){
		while(top > lst && cross(a[stk[top - 1]], a[stk[top]], a[i]) <= 0)
		  --top;
		stk[++top] = i;		
	}
	return top - 1;
}
bool End;
signed main(){
	n = read();
	for(int i = 1; i <= n; ++i)
	  A[i].Read();
	int len = Andrew(A, n);
	if(len == 2 || n < 4){
		puts("0");
		return 0;
	}
	if(len == 3){
		db now = 0, all = 1e18;
		now = fabs(cross(A[stk[1]], A[stk[2]], A[stk[3]]));
		for(int i = 1; i <= n; ++i){
			if(i == stk[1] || i == stk[2] || i == stk[3])
			  continue;
			all = min({all, fabs(cross(A[i], A[stk[1]], A[stk[2]])), fabs(cross(A[i], A[stk[2]], A[stk[3]])), fabs(cross(A[i], A[stk[3]], A[stk[1]]))});
		}
		printf("%.3lf\n", (now - all) / 2.0);
		return 0;
	}
	int j = 2, a = 1, b = 2;
	for(int i = 1; i <= len; ++i){
		while(cross(A[stk[i % len + 1]] - A[stk[i]], A[stk[j % len + 1]] - A[stk[j]]) < 0)
		  j = j % len + 1;
//		cerr << j << ' ' << cross(A[stk[i % len + 1]] - A[stk[i]], A[stk[j % len + 1]] - A[stk[j]]) << '\n';
		while(cross(A[stk[j]], A[stk[i]], A[stk[a]]) < cross(A[stk[j]], A[stk[i]], A[stk[a + 1]]))
		  a = a % len + 1;
		while(cross(A[stk[i]], A[stk[j]], A[stk[b]]) < cross(A[stk[i]], A[stk[j]], A[stk[b + 1]]))
		  b = b % len + 1;
		ans = max(ans, cross(A[stk[j]], A[stk[i]], A[stk[a]]) + cross(A[stk[i]], A[stk[j]], A[stk[b]]));
	}
	printf("%.3lf\n", ans / 2.0);
	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
