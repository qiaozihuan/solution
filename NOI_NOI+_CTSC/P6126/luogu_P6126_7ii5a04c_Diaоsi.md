[[JSOI2012] 始祖鸟](https://www.luogu.com.cn/problem/P6126)

思路其他题解已经讲得很清楚了，本篇题解主要补充如何处理无穷多解的情况。

首先我们根据第 $i$ 只始祖鸟的朋友个数 $M_i$ 的奇偶性列出如下方程：

- 当 $M_i$ 为偶数时，$x_{F_{i,1}}\oplus x_{F_{i,2}}\oplus\cdots\oplus x_{F_{i,M_i}}=0$
- 当 $M_i$ 为奇数时，$x_i\oplus x_{F_{i,1}}\oplus x_{F_{i,2}}\oplus\cdots\oplus x_{F_{i,M_i}}=1$

其中 $x_i=0/1$ 表示第 $i$ 只始祖鸟在下 $/$ 上游，由于异或运算可以视作 $\mathbb{Z}_2$ 内的加法，所以这些方程可以视作线性方程组，于是可以用高斯消元求解。

无解的情况很平凡，接下来讲讲怎么构造解。

由于矩阵不一定是满秩的，比如这份[数据](https://www.luogu.com.cn/paste/vz9y5vsi)，消元之后会出现自由元：

$$
\left(   \begin{array}{ccccc|c}   
1 &1 &1 &0 &1  &1 \\   
0 &0 &1 &0 &1  &1 \\   
0 &0 &0 &1 &1  &0 \\    
0 &0 &0 &0 &0  &0 \\ 
0 &0 &0 &0 &0  &0 \\ 
\end{array} \right) \\
$$

处理起来很简单，题目可以输出任意解，所以只需要将自由元钦定为 $0$，然后重新求解线性方程组即可。可以添加方程重新跑高斯消元，也可以直接在当前矩阵上消除，代码中采用的是第二种方法。

在构造解的时候，由于矩阵不一定满秩，所以主元的位置不一定是 $a_{ii}$，需要手动找到第一个不为 $0$ 的位置 $p$ 作为主元。若 $a_{ip}=b_i=1$，则计入答案。

可以用 ```std::bitset``` 优化至 $\mathcal{O}\left(\dfrac{n^3}{w}\right)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
using namespace std;
const int N=2010,M=20010,INF=0x3f3f3f3f;
inline int max(int x,int y){return x>y?x:y;}
inline int min(int x,int y){return x<y?x:y;}
inline void swap(int &x,int &y){x^=y^=x^=y;}
int n,m,cnt,ans[N];
bitset<N> a[N];
void xor_gauss(){
	for(int i=1,j=1;i<=n&&j<=n;j++){
		int i1=i;
		while(!a[i1][j]&&i1<=n)i1++;
		if(!a[i1][j])continue;
		std::swap(a[i1],a[i]);
		for(int k=i+1;k<=n;k++)
			if(a[k][j]!=0)a[k]^=a[i];
		i++;
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",&m);
		for(int j=1,k;j<=m;j++)
			scanf("%d",&k),a[i][k]=1;
		if(m&1)a[i][n+1]=a[i][i]=1;
	}
	xor_gauss();
	for(int i=n;i>=1;i--){
		int k=0;
		for(int j=1;j<=n;j++)
			if(a[i][j]){k=j;break;}//find pivot
		if(!k&&a[i][n+1]){//no solution
			puts("Impossible");
			return 0;
		}
		else if(!k)continue;
		for(int j=i-1;j>=1;j--)
			if(a[j][k])a[j]^=a[i];
		if(a[i][k]&&a[i][n+1])ans[++cnt]=k;
	}
	printf("%d\n",cnt);
	for(int i=1;i<=cnt;i++)
		printf("%d ",ans[i]);
	return 0;
}
```
