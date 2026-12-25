第一次写交互题，感觉很新颖，不是很会用。

那么说说思路吧。

### 第一问

第一问是不是简单题（？

根据数组单调性，收缩这个值域的边界，推出整个数组之后做一遍最大差分就行。

### 第二问

这个能想出来的是神人，很奇妙的解法。

首先根据鸽巢原理发现这个差分必须大于等于 $\frac{a_{max} - a_{min}}{n - 1}$ 好理解对罢。

这就造就了一个情况，就是咱们可以**根据值域**给这 $a_{min}$  到 $a_{max}$ 化成 $n - 1$ 段，这样的话每段内部是不是就不会出现答案了，因为你无论段内咋减都是小于刚才那个值的。

这个时候答案的两端就只能出现在不同段内了，然后又由于这个单调性，两个段中位置相邻的元素分别是左边段的最大值和右边段的最小值，因此算一下这个交界处是不是就可以了。

还要提一嘴的就是，如果一个值域是空的，跳过就好，保留之前的最小值。

### 题外话

由于是第一次做这个交互题，编译错误了无数回，认为有必要为新手说一下这个玩意的格式。

这个头文件用万能头就好，然后还要在外面包上题目中提到的"extern C"，可以看我代码。 


```cpp
#include <bits/stdc++.h>

long long a[100007];

extern "C" {
	void MinMax(long long  , long long  , long long* , long long*);
	
	long long findGap(int T , int N) {
		long long ans = 0;
		switch(T) {
			case 1 : {
				MinMax((long long)0 , (long long)1e18 , &a[1] , &a[N]);
				for(register int i = 2; i  <= (N + 1) / 2 ; ++i) {
					MinMax(a[i - 1]  + 1 , a[N - i + 2] - 1 , &a[i] , &a[N - i + 1]);
				}
				for(register int i = 1; i <= N - 1; ++i) {
					ans = std :: max(ans , a[i + 1] - a[i]);
				} 
				break;
			}
			case 2 : {
				long long Max , Min , block , lst;
				MinMax((long long)0 , (long long)1e18 , &Min , &Max);
				lst = Min;
				block = (Max - Min) / (N - 1) + (((Max - Min) % (N - 1)) ? 1 : 0); 
				
				for(long long i = Min + 1; i < Max; i += block) {
					long long j = std :: min(i + block - 1 , Max - 1) , l , r;
					MinMax(i , j , &l , &r);
					if(r != - 1) { 
						ans = std :: max(ans , l - lst);
						lst = r;
					}
				}
				ans = std :: max(ans , Max - lst);
				break;
			}
		}
		return ans;
	}
}
```
