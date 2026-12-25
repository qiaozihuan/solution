### 题目解析

这题要求我们构造一个边长为 $n$ 的数字三角形，满足相邻两个数组成的无序数对只出现一次，并且每行开头数字不同，每行数字不同，只包含 1 到 $n$ 的数字。

我们定义 vis 数组为无序数对是否出现。

我们先看看这个 vis 数组。是一个倒三角很美丽。

我们发现一个合法的构造方案会填满整个 vis 数组。而我们每行相邻的两个数对都有一个数重复，也就是每行的任意两个相邻数对在 vis 数组上要吗在同一行，要吗在同一列。

既然这样，我们就给他黏在一起，变成一条折线。

我们采取这样的填法。

```
xxxxx
3xxxx
31xxx
112xx
1224x

```

我们观察性质，发现原图中每一行都在一条斜线上，也就是两个不相交数对和相同，举个栗子，这个图中 1 的那行的数字就是 `1 5 2 4 3`，$1+5=2+4$，而数字 2 的那行就是 `2 5 3 4`，$2+5=3+4$.

随便找一下每行和的规律即可。

但是有一个问题就是当 $n$ 为偶数时不满足每列第一个都不一样的性质，那就把每行反过来即可。

代码很短。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e3+10;

int a[N][N]; 
int vis[N][N];

inline void fake_main(){
	int n,k; cin>>n>>k;
	for(int i=1;i<=n;i+=2){//我们把两行并在一起考虑，因为我们填满 vis 数组时是在右边放一条斜线，上面放一条斜线的。
		int tmp=n-i+1;
		for(int j=1;j<=n-i+1;j+=2){//第一条斜线。
			a[n-i+1][j]=tmp-(j+1)/2+1;
			a[n-i+1][j+1]=(n+2-i)-a[n-i+1][j];
		}
		tmp=i+1;
		for(int j=1;j<n-i+1;j+=2){//第二条斜线。
			a[n-i][j]=tmp+(j+1)/2-1;
			a[n-i][j+1]=(n+1+i)-a[n-i][j];
		}
	}
	
	if(n%2)
		for(int i=1;i<=n;i++){
			for(int j=1;j<=i;j++) cout<<a[i][j]<<" ";
			cout<<"\n";
		}
	else{
		for(int i=1;i<=n;i++){
			for(int j=i;j>=1;j--) cout<<a[i][j]<<" ";
			cout<<"\n";
		}
	}
}

signed main(){
	ios::sync_with_stdio(false);
	int t; t=1;
	while(t--) fake_main();
}

```
