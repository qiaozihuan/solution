题目大意很明确，不多说，直接上正文。

## 思路

朴素的暴力匹配复杂度 $O(n^2)$。但是通过之前重复利用状态中已匹配的信息来加速新的状态，$z$ 数组可以在 $O(n)$ 的时空复杂度内求得

## 具体方法
### 计算 $z$ 数组

求 $z(i)$ 的时候利用 $z_2$ 到 $z_{i-1}$。在算法中记当前已经求出的 $2$ 到 $i-1$ 对应的匹配段中右端点最靠右的匹配段为 $l,r$。

1. 初始化：$z[1] = m$（整个字符串 $b$ 与自身匹配），$l=0, r=0$
2. 对于 $i$ 从 $2$ 到 $m$：
   - 如果 $i \leq r$ 且 $z[i-l+1] < r-i+1$，则 $z[i] = z[i-l+1]$
   - 否则，$z[i] = \max(0, r-i+1)$，然后暴力扩展直到不能扩展
   - 如果 $i + z[i] - 1 > r$，更新 $l = i$，$r = i + z[i] - 1$

再具体代码中把 $(i\leq r) \land (z(i-l+1)\geq r-i+1)$ 与 $i>r$ 两种暴力扩展合并来写就行。

### 计算 $p$ 数组

先一个的求 Z 函数，然后利用 Z 函数在另一个上进行类似运算。

1. 同样的，初始化：$l=0, r=0$
2. 对于 $i$ 从 $1$ 到 $n$：
   - 如果 $i \leq r$ 且 $z[i-l+1] < r-i+1$，则 $p[i] = z[i-l+1]$
   - 否则，$p[i] = \max(0, r-i+1)$，然后暴力扩展匹配直到不能扩展
   - 如果 $i + p[i] - 1 > r$，更新 $l = i$，$r = i + p[i] - 1$

都算完了最后按题意计算出答案即可。

代码的整体复杂度 $O(n + m)$，因为每个字符最多被比较一次。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long //十年OI一场空，不开long long见祖宗
using namespace std;
using ll=long long;
inline void read(int& a) {
	int w = 1, c;a = 0;
	while ((c = getchar()) < '0' || c > '9') 
		if (c == '-') w = -1;
	do {
		a=a*10+(c ^48);
	} while ((c = getchar()) >= '0' && c <= '9');
	a *= w;
	return ;}
void write(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10);
	putchar(x%10+'0');
	return ;
}
const int N=2E7+10;
int n,m,z[N],p[N];char a[N],b[N];
void Z(){
	z[1]=m;
	int l=0,r=0;
	for(int i=2;i<=m;i++){
		if(i<=r and z[i-l+1]<r-i+1)z[i]=z[i-l+1];
		else {z[i]=max(0ll,r-i+1);while(i+z[i]<=m and b[z[i]+1]==b[i+z[i]])z[i]++;}
		if(i+z[i]-1>r)l=i,r=i+z[i]-1;
	}
}
void work(){
	int l=0,r=0;
	for(int i=1;i<=n;i++){
		if(i<=r and z[i-l+1]<r-i+1)p[i]=z[i-l+1];
		else {p[i]=max(0ll,r-i+1);while(i+p[i]<=n and p[i]<m and b[p[i]+1]==a[i+p[i]])p[i]++;}
		if(i+p[i]-1>r)l=i,r=i+p[i]-1;
	}
}
signed main() {
	cin>>(a+1)>>(b+1);
	n=strlen(a+1);
	m=strlen(b+1);
	Z();
	work();
	int ans=0;
	for(int i=1;i<=m;i++)ans^=1ll*i*(z[i]+1);
	write(ans);putchar('\n');
	ans=0;
	for(int i=1;i<=n;i++)ans^=1ll*i*(p[i]+1);
	write(ans);
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/234129242)

~~可以看出来，还是很慢的~~
