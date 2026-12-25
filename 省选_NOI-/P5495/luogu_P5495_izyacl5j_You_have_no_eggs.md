# 算法介绍

连蛋都知道的一件事，就是 $1$ 到 $n$ 所有数的因数个数和是 $O(n\log n)$ 级别的。

但是 CCF 出题人都知道直接暴力枚举过不了开 2s 的 $10^7$。

于是尝试卡常优化，最方便的就是循环展开。

循环展开也就是将一层循环手动展开为 8 层，这样你会发现一般的提交只会 T 两个点。

接着 `getnext` 写成一个宏，优化时间。

对于循环展开要用到的 $i$ 的一到八倍可以通过提前预处理计算，减少在循环展开里的运算次数。

发现只差非常少的时间了。

于是预处理 $i$ 的一到八倍时，可以通过递推位运算和加法实现避开乘法，这样就能过了。

# 正确性证明

时间挺玄的，常数极小所以能过。

# 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
#define uint unsigned int
uint seed;
#define getnext (seed^=seed<<13,seed^=seed>>17,seed^=seed<<5,seed)
int n;
uint a[20000010],b[20000010],ans;
int main() {
	cin>>n>>seed;
	for(int i=1;i<=n;++i) a[i]=getnext;
	for(int i=1;i<=n;++i){
		int j=1,i2=i<<1,i3=(i<<1)+i,i4=i2<<1,i5=i4+i,i6=i3<<1,i7=i6+i,i8=i4<<1;
        uint x=a[i];
		for(j=i;(j+i8)<=n;j+=i8){
			b[j]+=x;b[j+i]+=x;b[j+i2]+=x;b[j+i3]+=x;
			b[j+i4]+=x;b[j+i5]+=x;b[j+i6]+=x;b[j+i7]+=x;
		}
		while(j<=n) b[j]+=x,j+=i;
	}
	for(int i=1;i<=n;++i) ans^=b[i];
	cout<<ans;
	return 0;
}
```
