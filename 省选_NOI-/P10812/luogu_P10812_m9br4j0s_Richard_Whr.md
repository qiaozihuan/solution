赛后10min过题，考场思路就差一点点，没调出来原因竟是因为不想写 8 分的暴力当拍子。

很像一个游走类 dp，但是转移顺序很不好搞，主要是后效性无法处理。

发现只有 $i \rightarrow i+1$ 这种能往右走，而剩余两种都能只能向左走，如果只有这两个是可以直接做的。

再仔细思考会发现如果我们是从右向左进行 dp 的话，使用向右走这种操作后到达的点只能再贡献给更靠左的点，这些点都会在之后处理，因此这样的就解决后效性了。

对每个点设一个 $f_i$ ，表示走到当前这个点，有多少种方法不使用向右走的方法走到 $i$。

再设 $add_{i,j}$ 表示从 $i$ 向右一直走到 $j$ ，贡献上去的方案数。

此时转移就是比较容易的了：

$$f_i=\sum\limits_{i|k}(f_k+\sum\limits_{j=i+1}^{k}add_{j,k})+f_{i+1}$$

$$add_{i,j}=\sum\limits_{i|k,k>j}(\sum\limits_{l=j+1}^{k}add_{l,k}+f_k)$$

从右向左枚举要贡献向右走方案数到 $j$，每次贡献完之后加上 $j$ 的贡献即可，相当于做一个后缀和。

用 $f_i$ 维护 $f_k$ 的后缀和，开一个 $Add$ 维护 $add_{j,k}$ 的后缀和即可。

代码很短，记得卡常，取模非常慢，如果一直取模的话就会变成 $68$ 分。

另一个优化是 $k$ 要满足是 $i$ 的倍数，还要比 $j$ 大，设 $k= d \times i$，有 $d \times i > j$，$d > \frac{j}{i}$。

实测不加这个过不了，加上就飞快。



```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e3+10;
int f[N],add[N][N];
int n,mod;

inline void A(int &a,int b)
{
	if(a+b>=mod) a=a-mod+b;
	else a=a+b;
}

signed main()
{
	cin>>n>>mod;
	f[n]=1;
	for(int i=n-1;i>=1;i--)
	{
		int Add=0;
		for(int j=n;j>=i+1;j--)
		{
			A(add[i][j],(f[i]+Add)%mod);
			if(j%i==0) A(f[i],f[j]);
			for(int k=i*(j/i+1);k<=n;k+=i) A(Add,add[j][k]);
		}
		A(f[i],f[i+1]);
		A(f[i],Add);
	}
		
	cout<<f[1]<<"\n";
	return 0;
}
```
