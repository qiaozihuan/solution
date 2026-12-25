# 题解:P6347 [CCO 2017] 移动数组 

神秘构造题。

## 题意简述

给你一个 $n$ 行 $m$ 列的二维数组，可以通过 shift 操作改动这个数组。构造一个方案，把这个数组变成和谐数组。

其中“和谐数组”形如：

$\begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&14&15&16\end{matrix}$


## 解题思路

以 $4$ 行 $4$ 列的二维数组为例：

### 前 $n-1$ 行
对于前 $n-1$ 行，在不破坏已经复原的的部分的基础上，逐行逐列复原。

设一个数 $a$ 现在在 $(i,j)$ 位置，需要到 $(x,y)$ 位置。

若 $i \neq x,j \neq y$ :

现在需要把 $7$ 移到指定位置，可以将第 $x$ 列下移 $\left|j-y\right|$ 个单位，将目标数左右移动到第 $x$ 列，再将第 $x$ 列上移 $\left|j-y\right|$ 个单位。

$\begin{matrix}1&2&3&4\\5&6&16&8\\14&10&12&7\\13&9&15&11\end{matrix}  \Rightarrow \begin{matrix}1&2&15&4\\5&6&3&8\\14&10&16&7\\13&9&12&11\end{matrix} \Rightarrow \begin{matrix}1&2&15&4\\5&6&3&8\\10&16&7&14\\13&9&12&11\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\10&16&12&14\\13&9&15&11\end{matrix}$

若 $i = x,j \neq y$ :

将目标数左右移动，使其不在第 $x$ 列，转化成第一种情况。

若 $i \neq x,j = y$ :

可以将第 $x$ 列下移 $\left|j-y\right|$ 个单位，将目标数左右移动，离开第 $x$ 列，再将第 $x$ 列上移 $\left|j-y\right|$ 个单位。转化成前两种情况。

~~若 $i = x,j = y$ :已复原~~

### 最后一行

解决前 $n-1$ 行需要借用下面的一行，考虑使用其它方法解决最后一行。

观察到解决前 $n-1$ 行所用的图示再加一步变成：

$\begin{matrix}1&2&3&4\\5&6&16&8\\14&10&12&7\\13&9&15&11\end{matrix}  \Rightarrow \begin{matrix}1&2&15&4\\5&6&3&8\\14&10&16&7\\13&9&12&11\end{matrix} \Rightarrow \begin{matrix}1&2&15&4\\5&6&3&8\\10&16&7&14\\13&9&12&11\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\10&16&12&14\\13&9&15&11\end{matrix}\Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\14&10&16&12\\13&9&15&11\end{matrix}$

这个过程中 $7,16,12$ 轮换了位置，发现形如 $ABA'B'$ （ $A,B,A',B'$ 都代表单个 shift 操作，且 $A$ 与 $A'$ 效果相反、 $B$ 与 $B'$ 效果相反、 $A$ 与 $B$ 方向互相垂直）的操作序列能轮换二维数组中“L形”的三个元素的位置。将这种操作序列叠加，即可轮换二维数组中同一行的三个元素的位置。

举例：

第一个三轮换：

$\begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&15&16&14\end{matrix} \Rightarrow \begin{matrix}1&2&3&14\\5&6&7&4\\9&10&11&8\\13&15&16&12\end{matrix} \Rightarrow \begin{matrix}1&2&3&14\\5&6&7&4\\9&10&11&8\\16&12&13&15\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&15\\16&12&13&14\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&15\\13&14&16&12\end{matrix} $

第二个三轮换：

$\begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&15\\13&14&16&12\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&15\\12&13&14&16\end{matrix} \Rightarrow \begin{matrix}1&2&3&16\\5&6&7&4\\9&10&11&8\\12&13&14&15\end{matrix} \Rightarrow \begin{matrix}1&2&3&16\\5&6&7&4\\9&10&11&8\\13&14&15&12\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&14&15&16\end{matrix}$

对于前 $m-2$ 个元素，用一种类似选择排序的方式复原，将一个元素现在的位置，目标位置，和一个“中转位置”三轮换，使该元素到目标位置。（上图中 $14$ 从 $(4,4)$ 到 $(4,2)$ ，中转位置是 $(4,3)$ ）。

做完以上操作，这个数组可能已经变成和谐数组，也可能变成以下情况：

$\begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&14&16&15\end{matrix}$

将第 $n$ 行向右移动一个单位，再从左到右做 $\frac{m-2}{2}$ 次三轮换即可变成和谐数组。

$\begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&14&16&15\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\15&13&14&16\end{matrix} \Rightarrow \begin{matrix}1&2&3&4\\5&6&7&
8\\9&10&11&12\\13&14&15&16\end{matrix}$

## 代码展示

Talk is easy,show you the code!

``` cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
struct zb{
	int x,y;
}z[20000];
int an[110000][3],ans;
int a[110][110],b[2000];
void down(int x,int k){
	k%=n;++ans;
	an[ans][0]=2;
	an[ans][1]=x;
	an[ans][2]=k;
	memset(b,0,sizeof(b));
	for(int i=1;i<=n;i++)b[(i+k-1)%n+1]=a[i][x];
	for(int i=1;i<=n;i++)a[i][x]=b[i];
	for(int i=1;i<=n;i++)z[a[i][x]]={i,x};
}
void up(int x,int k){
	down(x,n-k);
}
void right(int x,int k){
	k%=m;++ans;
	an[ans][0]=1;
	an[ans][1]=x;
	an[ans][2]=k;
	memset(b,0,sizeof(b));
	for(int i=1;i<=m;i++)b[(i+k-1)%m+1]=a[x][i];
	for(int i=1;i<=m;i++)a[x][i]=b[i];
	for(int i=1;i<=m;i++)z[a[x][i]]={x,i};
}
void left(int x,int k){
	right(x,m-k);
}
int turn(int x,int mo){
	return x%mo?(x%mo+mo)%mo:mo;
}
void input(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			z[a[i][j]]={i,j};
		}
	}
}
void solve(){
	int cnt=0;

    //前（n-1)行
	for(int i=1;i<n;i++){
		for(int j=1;j<=m;j++){
			if(z[cnt].x==i&&z[cnt].y==j){
				cnt++;
				continue;
			}
			if(z[cnt].x==i){
				int xx=z[cnt].x,yy=z[cnt].y;
				down(yy,1);
				left(z[cnt].x,1);
				up(yy,1);
			}
			if(z[cnt].y==j)left(z[cnt].x,1);
			int xx=z[cnt].x,yy=z[cnt].y;
			down(j,xx-i);
			right(xx,turn(j-yy,m));
			up(j,xx-i);
			cnt++;
		}
	}

    //第n行前（n-2)个元素
	for(int i=1;i<=m-2;i++){
		int xx=z[cnt].x,yy=z[cnt].y;
		if(z[cnt].x==n&&z[cnt].y==i){
			cnt++;
			continue;
		}
		if(yy==m){
			down(m,1);
			right(n,m-i);
			up(m,1);
			left(n,m-i);
			right(n,1);
			down(m,1);
			left(n,1);
			up(m,1);
		}else{
			down(m,1);
			right(n,m-yy);
			up(m,1);
			left(n,m-yy);
			right(n,m-i);
			down(m,1);
			left(n,m-i);
			up(m,1);		
		}
		cnt++;
	}cnt++;
	if(z[cnt].x==n&&z[cnt].y==m)return;

    //最后2个元素
	right(n,1);
	for(int i=3;i<m;i+=2){
		down(i,1);
		right(n,1);
		up(i,1);
		left(n,1);
		right(n,2);
		down(i,1);
		left(n,2);
		up(i,1);
	}
	
}
void out(){
	cout<<ans<<endl;
	for(int i=1;i<=ans;i++){
		for(int j=0;j<3;j++){
			cout<<an[i][j]<<' ';
		}cout<<endl;
	}
}
int main(){
	input();
	solve();
	out();
	return 0;
}
```
