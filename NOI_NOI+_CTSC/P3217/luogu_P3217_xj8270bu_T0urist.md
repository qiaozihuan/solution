蒟蒻的第一篇紫题题解，望大家多多包涵不足。

感谢 [lht](https://www.luogu.com.cn/user/858094) 大佬提供帮助。

[原题传送门](https://www.luogu.com.cn/problem/P3217)

#### 前置知识

1. 矩形性质。
2. 两点距离公式：对于 $P_1(x_1 , y_1)$，$P_2(x_2 , y_2)$，有 $d = \sqrt{(x_1-x_2)\times(x_1-x_2)+(y_1-y_2)\times(y_1-y_2)}$。
3. 中点坐标公式：对于 $P_1(x_1 , y_1)$，$P_2(x_2 , y_2)$，有 $P_{mid}(\frac{x_1+x_2}{2},\frac{y_1+y_1}{2})$。

把这道题想简单一点，暴力枚举矩形的每一个点，判断这四个点能不能满足矩形的性质。

$O(n^4)$ 的暴力，很简单也会 ~~TLE~~，这里不贴代码了。

#### 优化思路

矩形的性质有：

1. 矩形对角线相等。
2. 矩形对角线互相平分。

发现点与点之间的匹配实际上是线段与线段之间的匹配，所以根据矩形有关对角线的性质，可以两层循环枚举矩形对角线，进行线段匹配。

另外，对线段排序。因为排完序以后，关键字具有单调性，可以记录上一次失配的位置，从失配处开始重新匹配，就能避免不必要的匹配。

时间复杂度就成了排序的复杂度：$O(n^2 \log^2n)$。

#### 代码实现

1. 预处理 $n^2$ 条线段，同时记录线段的线段两端点坐标，线段中点坐标，线段的长度。

2. 线段排序。

3. 线段匹配。

#### 注意事项

1. 开 `long long`。
2. 使用 `sqrtl` 好像会错，只能使用 `sqrt`。
3. 我在计算线段长度时没有开根，储存长度平方，最后开根，防止精度丢失。

**Code**

```c++
# include <bits/stdc++.h>
using namespace std;

typedef long long LL;
typedef long double LDB;

const int N = 1510;

int n, cnt, fail;
LL ans;

LL s(LL x){
	return x * x;
}

LL dis(LL x1, LL y1, LL x2, LL y2){ // 两点距离 
	return s(x1 - x2) + s(y1 - y2);
}

struct point{ // 点的信息 
	LL x, y;
}p[N];

struct line{ // 线段信息 
	LL x1, y1, x2, y2, midx, midy, len; //midx，midy是中点坐标，len是线段长度 
}l[N * N];

bool cmp(line a, line b){
	if(a.midx == b.midx){
		if(a.midy == b.midy) return a.len < b.len;
		return a.midy < b.midy;
	}
	
	return a.midx < b.midx;
}

int main(){
	ios::sync_with_stdio(0); 
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	
	for(int i = 1; i <= n; i ++) cin >> p[i].x >> p[i].y;
	
	for(int i = 1; i <= n; i ++){
		for(int j = i + 1; j <= n; j ++){ // 预处理线段 
			cnt ++;
			l[cnt].x1 = p[i].x, l[cnt].x2 = p[j].x;
			l[cnt].y1 = p[i].y, l[cnt].y2 = p[j].y;	
			l[cnt].midx = p[i].x + p[j].x;
			l[cnt].midy = p[i].y + p[j].y;
			l[cnt].len = dis(p[i].x, p[i].y, p[j].x, p[j].y);
		}
	}
	
	sort(l + 1, l + 1 + cnt, cmp);
	
	fail = 0; // 失配点 
	for(int i = 1; i <= cnt; i ++){
		if(l[fail].midx != l[i].midx || l[fail].midy != l[i].midy){
			fail = i; // 更新失配点 
			continue; 
		}
		 
		for(int j = fail; j < i; j ++){ // 注意从失配处开始循环，对角线已经平分 
			if(l[i].len != l[j].len) continue; // 对角线相等 
			ans = max(ans, (LL)(sqrt(s(l[i].x1 - l[j].x1) + s(l[i].y1 - l[j].y1)) * sqrt(s(l[i].x1 - l[j].x2) + s(l[i].y1 - l[j].y2)))); //更新答案
		}
	}
	
	cout << ans;
	
	return 0;
}
```

**温馨提示：别抄题解。**

大家的支持就是本蒟蒻坚持最大的动力。

完结撒花！
