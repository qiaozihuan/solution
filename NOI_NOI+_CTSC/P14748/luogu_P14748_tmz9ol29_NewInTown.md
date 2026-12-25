不难发现，对于每个点的操作对答案的影响是独立的，设 $a_{i,j}$ 为翻转第一行第 $i$ 个点对最后一行第 $j$ 个点照成的影响。

注意到性质：$a_{x-1,y} \oplus a_{x+1,y} \oplus a_{x,y-1} \oplus a_{x,y+1} =0$（边界外如 $a_{0,x}$ 和 $a_{x,0}$ 视为 $0$ ）（我们将该性质命名为性质 A，后续将进行证明）。

于是我们可以只反转第一行第一列的灯，遍历矩阵计算出 $a_{1,1}$ 至 $a_{1,m}$ 。

然后根据性质 A， $a_{x,y}=a_{x-1,y-1}\oplus a_{x-1,y+1}\oplus a_{x-2,y}$ 。

于是可以计算出整个 $a$ 矩阵，然后可以对每一个询问分别计算出每个点的贡献，最后异或上初始第一行都不翻转选最后一行的答案即可，使用 bitset 优化，时间复杂度 $O(\frac{nm+m^2q}w)$。





性质 A 的证明：

下文中的计算都是在模 2 意义下的计算。

定义 $m \times m$ 的转移矩阵 $T$，其中 $T_{i,j}=1$ 当且仅当 $|i-j| \le 1$。
$$
T = \begin{bmatrix}
1 & 1 & 0 & \cdots & 0 \\
1 & 1 & 1 & \cdots & 0 \\
0 & 1 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1
\end{bmatrix}
$$
不难发现，$T$ 和单位矩阵 $I$ 满足性质 A。

若 $m \times m$ 的矩阵b满足性质 A，$bT$ 对2取模后也满足性质 A，证明略。

设 $v_i$ 为 $m \times m$ 的矩阵，表示第i行当前的状态，$v_0=$ 零矩阵 

$v_{i,j,k}$表示我们 我们 题目中仅翻转第一行第 $j$ 列的灯作为初始情况，此时第 $i$ 行的第 $k$ 个灯的状况。

所以 $v_1 = T$，$v_2=I$ 。在推理到 $v_1$ 到 $v_{n-1}$ 都为零矩阵后 $v_n$ 就是我们要求的 $a$ 矩阵。

在推理到第 $i$ 行的时候，我们的步骤是：

1 $v_i=v_i + (v_{i-1}T)$

2 $v_{i+1}=v_{i+1}+ v_{i-1}$

3 $v_{i-1}=$ 零矩阵

注意到，两个满足性质 A 的矩阵相加后仍然满足性质 A，所以整个推理过程 $v_i$ 都满足性质 A，所以最后矩阵 $a$ 满足性质 A。

附上 std：

```cpp
#include<iostream>
#include<cstring>
#include<cstdio>
#include<bitset>
using namespace std;
const int MAXN=300005,MAXM=3005;
bitset<MAXM>b[MAXM],ans,init,a[3];
char c[MAXM];
void work(int n,int m,int bj){
	for(int i=1;i<n;i++){
		a[i%3][0]=1;
		a[i%3][m+1]=1;
		a[i%3]=~a[i%3];
		a[(i+1)%3]^=a[i%3];
		a[(i+1)%3]^=a[i%3]<<1;
		a[(i+1)%3]^=a[i%3]>>1;
		a[(i+2)%3]^=a[i%3];
		if(bj)a[i%3].set();
		else a[i%3].reset();
	}
}
int main() {
	int n,m,q;
	cin>>n>>m>>q;
	work(n,m,0);
	init=a[n%3];
	a[1].set();
	a[2].set();
	a[0].set();
	a[1][1]=0;
	a[1][2]=0;
	a[2][1]=0;
	work(n,m,1);
	b[1]=~a[n%3];
	for(int i=1;i<m;i++){
		b[i][0]=0;
		b[i][m+1]=0;
		b[i+1]=b[i-1]^(b[i]<<1)^(b[i]>>1);
	}
	while(q--){
		ans=init;
		scanf("%s",c+1);
		for(int i=1;i<=m;i++)if(c[i]=='1')ans^=b[i];
		for(int i=1;i<=m;i++)printf("%c",ans[i]==1?'1':'0');
		printf("\n");
	}
	return 0;
}
```
