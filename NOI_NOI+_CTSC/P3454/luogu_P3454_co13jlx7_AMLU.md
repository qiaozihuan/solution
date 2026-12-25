## P3454 [POI 2007] OSI-Axes of Symmetry

[题目链接](https://www.luogu.com.cn/problem/P3454)。

参考本题第一篇及倒数第二篇题解。

题目希望求出多边形的对称轴数目，现将其转化为字符串问题。

将多边形的边、角信息交替记录（为一个环），则“某直线为对称轴”等价于“从此直线与多边形的一个交点处断环为链，得到的序列为一个回文串”。

则原问题即求：有多少个位置可以使断环后的序列为回文串。

> 注意：求出的位置数为对称轴数的二倍，因为一条对称轴与多边形有两个交点。

下面求解这个问题。

**一、如何记录边角信息：**

由于 double 的精度问题，我们希望存下的数都为整数。

1. 边：边长的平方一定为整数，存边长的平方即可。存一个边序列。

2. 角：无论是角度值还是弧度制，都不为整数且不好算。考虑进行转化。把角的两边看作两个向量，则可以通过这两个向量的点积和叉积来确定一个角。（已知两边的点积和叉积即可确定一个角，此处不提供证明）存一个角序列（pair 类型）。

本题提供了各顶点的坐标信息，所以用向量点积、叉积的坐标公式。

点积：
$$x \cdot y=x_1x_2+y_1y_2$$


叉积：
$$x \times y=x_1y_2-x_2y_1$$

由于本题数据范围为 $-10^8 \le x_i, y_i \le 10^8$，边角序列值域过大，直接计算会出错，所以需对边角序列分别离散化。
> 为什么值域大会导致哈希出错：哈希相当于把一个序列中的每一个数（设为 $a$）都转化为一个 $base$ 进制数的一位，若 $base$ 小于 $a$，相当于需要让一个十位数的某一位等于 $11$，显然是不行的。

如何离散化：对边角序列分别排序并去重，则每个再边角序列中出现过的数都对应一个在去重后序列中的位置。这个位置就可以代表这条边/这个角离散化后的值。具体代码如下：
```cpp
sort(e+1, e+n+1); 
		int lene = unique(e+1, e+n+1)-e-1; 
		sort(a+1, a+n+1);  
		int lena = unique(a+1, a+n+1)-a-1; 
		for(int i = 1; i <= n; i++){
			q[2*i-1] = lower_bound(e+1, e+lene+1, edge[i])-e; 
			q[2*i] = lower_bound(a+1, a+lena+1, angle[i])-a; 
		}
```
**二、如何处理环：**

断环为链经典操作。从任意位置断环为链，将序列复制为原来的两倍，枚举其上序列。

> 注意：此处枚举的序列为长为 $2n+1$ 的序列，因为边角信息交替记录共 $2n$ 个，如果序列长为 $2n$，则开头为边结尾为角，或开头为角结尾为边，开头结尾不同，一定不为回文。

**三、如何判断一个串为回文串：**

对序列正反分别求一遍哈希，如果结果相同则证明是回文串。

**四、完整代码：**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 

const int maxn = 1e5+10, base = 1145141, mod = 1e9+9; 
int t, n; 
int x[maxn], y[maxn]; 
int e[maxn], edge[maxn];
pair<int, int> a[maxn], angle[maxn]; 
//去重后的；实际序列
int q[maxn*2]; //边和角离散化后的序列 
int h1[maxn*4], h2[maxn*4]; 
int b[maxn*4]; //base的i次方 

int cal1(int l, int r){
	return ((h1[r]-h1[l-1]*b[r-l+1])%mod+mod)%mod; 
}

int cal2(int l, int r){
	return ((h2[l]-h2[r+1]*b[r-l+1])%mod+mod)%mod; 
}

signed main(){
	scanf("%lld", &t); 
	b[0] = 1, b[1] = base; 
	for(int i = 2; i <= 4*maxn-10; i++) b[i] = b[i-1]*base%mod; 
	while(t--){
		scanf("%lld", &n); 
		for(int i = 1; i <= n; i++) scanf("%lld%lld", &x[i], &y[i]); 
		for(int i = n+1; i <= n+5; i++) x[i] = x[i-n], y[i] = y[i-n]; 
		for(int i = 1; i <= n; i++){
			e[i] = edge[i] = (x[i+1]-x[i])*(x[i+1]-x[i])+(y[i+1]-y[i])*(y[i+1]-y[i]);
		}
		for(int i = 1; i <= n; i++){
			int n1 = i, n2 = i+1, n3 = i+2; 
			pair<int, int> v1 = {x[n1]-x[n2], y[n1]-y[n2]}; 
			pair<int, int> v2 = {x[n3]-x[n2], y[n3]-y[n2]}; 
			int p1 = v1.first*v2.first+v1.second*v2.second; //点积
			int p2 = v1.first*v2.second-v1.second*v2.first; //叉积
			a[i] = angle[i] = {p1, p2};  
		}
		sort(e+1, e+n+1); 
		int lene = unique(e+1, e+n+1)-e-1; 
		sort(a+1, a+n+1);  
		int lena = unique(a+1, a+n+1)-a-1; 
		for(int i = 1; i <= n; i++){
			q[2*i-1] = lower_bound(e+1, e+lene+1, edge[i])-e; 
			q[2*i] = lower_bound(a+1, a+lena+1, angle[i])-a; 
		}
		for(int i = 2*n+1; i <= 4*n; i++) q[i] = q[i-(2*n)]; 
		for(int i = 1; i <= 4*n; i++) h1[i] = (h1[i-1]*base%mod+q[i])%mod; 
		for(int i = 4*n; i >= 1; i--) h2[i] = (h2[i+1]*base%mod+q[i])%mod; 
		int ans = 0; 
		for(int i = 1; i <= 2*n; i++){
			int j = i+2*n; 
			if(cal1(i, j) == cal2(i, j)) ans++;
		}
		printf("%lld\n", ans/2); 
	} 
	return 0; 
}
```
