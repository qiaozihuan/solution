## 思路
设本次、上次、上上次选取的数大小分别为 $a_1,a_2,a_3$，注意到，对于每次选取：
* 若在第一、二行选，我们只关心 $a_1,a_2$ 的大小关系；
* 若在第三行选，只关心 $a_1,a_2,a_3$ 的大小关系。

考虑 **DP**。设 $f_{i,op\in\{0,1,2,3\}}$ 表示选取到第 $i$ 列的最大选取个数，且当前选取的数是：
* $a_{i,1}$（$op=0$）；
* $a_{i,2}$（$op=1$）；
* $a_{i,3}$，且不比第三行选取的上上个数（若存在）小（$op=2$）；
* $a_{i,3}$，且不比第三行选取的上上个数（若存在）大（$op=3$）。

令 $id_{op}=\begin{cases}1(op=0)\\
2(op=1)\\
3(op=2\lor op=3)\end{cases}$，

则转移式：
$$
f_{i,op}=\begin{cases}\displaystyle \max_{i'\in[1,i)\land op'\in\{1,2,3,4\}\land a_{i',id_{op'}}\le a_{i,id_{op}}}f_{i',op'}+1(op=0)\\\displaystyle \max_{i'\in[1,i)\land op'\in\{1,2,3,4\}\land a_{i',id_{op'}}\ge a_{i,id_{op}}}f_{i',op'}+1(op=1)\\\displaystyle \max_{i'\in[1,i)\land op'\in\{1,2,3\}\land a_{i',id_{op'}}\le a_{i,id_{op}}}f_{i',op'}+1(op=2)\\\displaystyle \max_{i'\in[1,i)\land op'\in\{1,2,4\}\land a_{i',id_{op'}}\ge a_{i,id_{op}}}f_{i',op'}+1(op=3)\\
\end{cases}
$$
直接暴力转移时间复杂度 $O(n^2)$，期望得分 $60$ 分。

考虑优化。发现其算法与[最长上升子序列](https://blog.csdn.net/lxt_Lucia/article/details/81206439 "最长上升子序列")（例题：[P1020](https://www.luogu.com.cn/problem/P1020 "P1020 [NOIP 1999 提高组] 导弹拦截")）类似，可以用**树状数组或线段树**优化。具体地，将数列 $a_{n,1},a_{n,2},a_{n,3}$ 离散化后，分别建立两个树状数组 $c,c'$，元素 $c_i,c'_i$ 分别表示当前以 $[i-\operatorname{lowbit}(i)+1,i],[i,i+\operatorname{lowbit}(i)-1]$ 数值结尾的最长波动子序列长度，分别用于优化不降和不升的 DP。

时间复杂度 $O(n\log n)$，期望得分 $100$ 分。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+20,M=3*N;
int n,a[3][N],b[M],t,m,f[N][4],ans;
struct bit1
{
	int c[M];
	void add(int x,int y)
	{
		for(;x<=m;x+=x&-x)
			c[x]=max(c[x],y);
		return;
	}
	int query(int x)
	{
		int res=0;
		for(;x;x-=x&-x)
			res=max(res,c[x]);
		return res;
	}
}t1[4];
struct bit2
{
	int c[M];
	void add(int x,int y)
	{
		for(;x;x-=x&-x)
			c[x]=max(c[x],y);
		return;
	}
	int query(int x)
	{
		int res=0;
		for(;x<=m;x+=x&-x)
			res=max(res,c[x]);
		return res;
	}
}t2[4];
int main()
{
	scanf("%d",&n);
	for(int i=0;i<3;++i)
		for(int j=1;j<=n;++j)
			scanf("%d",&a[i][j]),
			b[++t]=a[i][j];
	sort(b+1,b+t+1);
	m=unique(b+1,b+t+1)-b-1;
	for(int i=0;i<3;++i)
		for(int j=1;j<=n;++j)
			a[i][j]=lower_bound(b+1,b+m+1,a[i][j])-b;//离散化
	for(int j=1;j<=n;++j)
	{
		for(int i=0;i<=3;++i)//第一行的转移
			f[j][0]=max(f[j][0],t1[i].query(a[0][j])+1);
		for(int i=0;i<=3;++i)//第二行的转移
			f[j][1]=max(f[j][1],t2[i].query(a[1][j])+1);
		for(int i=0;i<=3;++i)//第三行的转移（无法从第四行转移而来）
			if(i!=3)
				f[j][2]=max(f[j][2],t1[i].query(a[2][j])+1);
		for(int i=0;i<=3;++i)//第四行的转移（无法从第三行转移而来）
			if(i!=2)
				f[j][3]=max(f[j][3],t2[i].query(a[2][j])+1);
		for(int i=0;i<=3;++i)//将新值插入树状数组
			t1[i].add(a[min(2,i)][j],f[j][i]),
			t2[i].add(a[min(2,i)][j],f[j][i]);
		for(int i=0;i<=3;++i)
			ans=max(ans,f[n][i]);
	}
	printf("%d",ans);
	return 0;
}
```
