先考虑查询一次答案 DP 怎么做到 $\mathcal{O}(n)$。

考虑不是环的情况，可以设 $f_{i,j}$ 表示前 $i$ 个人，以第 $i$ 个人为结尾连续 $j$ 个人举起海报的答案。

可以很轻松的列出转移方程：

$f_{i,0}=\max (f_{i-1,0},f_{i-1,1},f_{i-1,2},f_{i-1,3}) $

$f_{i,j} = f_{i-1,j-1} + a_i$

最后答案是 $\max (f_{n,0},f_{n,1},f_{n,2},f_{n,3})$。

因为 $j$ 的范围是 $[0,3]$ 的，转移的时间复杂度是可以看成 $\mathcal{O}(n)$ 的。

现在想环上的情况。

看到环自然想到断环，但这道题要求最多有三个人同时举起海报，可以直接再加上一维，表示从 $1$ 开始时连续举起海报的人的数量。

设 $f_{i,j,k}$ 表示开头已经有 $i$ 人举起海报，前 $j$ 个人，以第 $j$ 个人为结尾连续 $k$ 个人举起海报的答案。

初始化时，将 $f_{i,i+1,0}$ 设为前 $i$ 人的海报的美观度的和。

然后让第二维从 $i+2$ 的地方开始转移，中间的转移方程和之前一样，因为实际上 $i$ 并没有参与转移。

在统计答案的时候，因为前 $i$ 人已经举起海报，所以结尾能举起海报的人不超过 $3-i$ 个，所以答案是 $max\{f_{i,n,k}\}(k\leq3-i)$。


时间复杂度同样 $\mathcal{O}(n)$，~~和之前比只是常数大了点~~。

接下来将转移方程写成广义矩阵乘法的形式，然后就能套线段树愉快 DDP 了。

这里只写后两个维度的，第一个维度可以直接用四个矩阵代替。

$
\left[
\begin{array}{l}
f_{i-1,0} & f_{i-1,1} & f_{i-1,2} & f_{i-1,3}\\
\end{array}
\right]
\times
\left[
\begin{array}{l}
0 & a_i & -\infty & \infty\\
0 & -\infty & a_i & -\infty\\
0 & -\infty & -\infty & a_i\\
0 & -\infty & -\infty & -\infty\\
\end{array}
\right]=
\left[
\begin{array}{l}
f_{i,0} & f_{i,1} & f_{i,2} & f_{i,3}\\
\end{array}
\right]
$

要特殊设置开头的一部分矩阵，或着不去查询那一块地方。

修改时更新对应位置的矩阵，注意如果改的位置 $i \leq 3$，这个位置不会被修改，但一部分的初始化的矩阵会被修改。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MaxN=40000,Fnf=-1e15;
int n,a[MaxN+1],q;
	
struct Matrix{
	Matrix(){}
	Matrix(const vector<vector<int> >&vec){
		for(int i=0;i<4;i++)
			for(int j=0;j<4;j++)
				mat[i][j]=vec[i][j];
	}
	int mat[4][4];
	int*operator[](int index){return mat[index];}
	const int*operator[](int index)const{return mat[index];}
	Matrix operator*(const Matrix&obj)const{
		Matrix res;
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				res[i][j]=Fnf;
				for(int k=0;k<4;k++)
					res[i][j]=max(res[i][j],mat[k][j]+obj[i][k]);
			}
		}
		return res;
	}
};
struct Node{
	Matrix mat[4];
	int l,r;
}tree[MaxN*4+1];
int Left(int u){return u<<1;}
int Right(int u){return u<<1|1;}
void PushUp(int u){
	for(int i=0;i<4;i++)tree[u].mat[i]=tree[Left(u)].mat[i]*tree[Right(u)].mat[i];
}
void Update(int u){
	if(tree[u].l!=tree[u].r)return;
	int l=tree[u].l;
	for(int i=0;i<4;i++){
		if(l<=i){
			tree[u].mat[i]=vector<vector<int> >{
				{0	,Fnf,Fnf,Fnf},
				{Fnf,0	,Fnf,Fnf},
				{Fnf,Fnf,0	,Fnf},
				{Fnf,Fnf,Fnf,0	}
			};
		}else if(l==i+1){
			int sum=0;
			for(int j=1;j<=i;j++)sum+=a[j];
			tree[u].mat[i]=vector<vector<int> >{
				{sum,Fnf,Fnf,Fnf},
				{Fnf,0	,Fnf,Fnf},
				{Fnf,Fnf,0	,Fnf},
				{Fnf,Fnf,Fnf,0	}
			};
		}else{
			tree[u].mat[i]=vector<vector<int> >{
				{0	,0	,0	,0	},
				{a[l],Fnf,Fnf,Fnf},
				{Fnf,a[l],Fnf,Fnf},
				{Fnf,Fnf,a[l],Fnf}
			};
		}
	}
}
void Build(int u,int l,int r){
	tree[u].l=l,tree[u].r=r;
	if(l==r){
		Update(u);
		return;
	}
	int mid=(l+r)/2;
	Build(Left(u),l,mid);
	Build(Right(u),mid+1,r);
	PushUp(u);
}
void Modify(int u,int pos){
	if(pos<tree[u].l||tree[u].r<pos)return;
	if(tree[u].l==tree[u].r){
		Update(u);
		return;
	}
	Modify(Left(u),pos);
	Modify(Right(u),pos);
	PushUp(u);
}
int Calc(){
	int ans=0,sum=0;
	for(int i=0;i<4;i++){
		for(int k=0;k<4-i;k++)ans=max(ans,tree[1].mat[i][k][0]);
		sum+=a[i+1];
	}
	return ans;
}
void Solve(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	Build(1,1,n);
	cout<<Calc()<<'\n';
	cin>>q;
	for(int i=1;i<=q;i++){
		int u,v;
		cin>>u>>v;
		a[u]=v;
		Modify(1,u);
		if(u<4)for(int j=1;j<=4;j++)Modify(1,j);
		cout<<Calc()<<'\n';
	}
}
#undef int
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	Solve();
	return 0;
}
```

###### ~~后记：考试时把暴力 DP 附了上去保底结果特判没写对真保底了。~~
