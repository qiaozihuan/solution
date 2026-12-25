# P9837 汪了个汪 题解

[题目传送门](https://www.luogu.com.cn/problem/P9837)。

### 思路

首先先算出这种数对的个数。

先选择第一个数，有 $n$ 种选法，此时还剩 $n-1$ 个数，又因为无序，所以总个数为 $\frac{n\times(n-1)}2$。

再看这个金字塔结构，第一行没有数对，第二行有 $1$ 个，第三行有 $2$ 个，以此类推，第 $n$ 行有 $n-1$ 个。总共也是 $\frac{n\times(n-1)}2$ 个。

所以我们可以想出如下构造，我们让每一行的差依次增加，第 $1,2$ 个数相差 $1$，第 $2,3$ 个数相差 $2$，以此类推，并且在这一行奇数位置的数不大于第一个数，偶数位置的数小于第一个数。

然后我们设第一个数为 $x$，依次加减差就可以构造出来了，但是我们需要将构造出来的数列按长度重新排序。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 4005
using namespace std;
int n,t,fir[N],cnt;
signed main(){
	scanf("%lld%lld",&n,&t);
	if(n&1){//预处理每一行第一个数 
		for(int i=n;i>=1;i-=2){
			fir[i]=n/2+1+(n-i)/2;
		}for(int i=2;i<n;i+=2){
			fir[i]=i/2;
		}
	}else{
		for(int i=n-1;i>=1;i-=2){
			fir[i]=n/2+1+(n-i)/2;
		}for(int i=n;i>=2;i-=2){
			fir[i]=i/2;
		}
	}for(int i=1;i<=n;i++){
		cout<<fir[i]<<' ';//输出第一个数 
		cnt=1;
		for(int j=2;j<=i;j++){//加减交替构造 
			if(cnt>0){
				cout<<cnt+fir[i]<<' ';
				cnt*=(-1);
			}else{
				cout<<cnt+fir[i]<<' ';
				cnt*=(-1);
				cnt++;
			}
		}cout<<'\n';
	}
	return 0;
}
```
