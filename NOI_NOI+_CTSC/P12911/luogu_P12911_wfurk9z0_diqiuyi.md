可能比较简单的做法。

考虑递归地构造，目标是让 $k\to \lfloor k/2\rfloor$。

$k$ 为偶数时，有如下办法：
```
A.#
.B
#
```
这样可以把从 A 出发的 $k$ 条路径转化到从 B 出发的 $k/2$ 条路径。

$k$ 为奇数可以这样：
```
A..#
..B
.#
.#
....
```
当 $k=1$ 时随便构造一下即可。

但奇数时每次会消耗 $2$ 列，这样 $k$ 只能到 $2^{n/2}$。但是 $k$ 为奇数时可以行列互换，变成这样：
```
A......
..####.
.B    .
#     .
```
那优先消耗行列中剩余更多的那个即可，$k$ 可以到 $2^{2n/3}$ 级别。

注意这个构造需要第 $n$ 行和第 $n$ 列留空，以防 $k$ 是奇数时单独留出的路径无法到达 $(n,n)$。
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
int B=100;
char a[105][105];
ll k;
void solve(int n,int m,ll k){
	if(k==1){
		for(int i=n;i<B;i++) a[i][m+1]='#';
		return ;
	}
	if(k&1){
		if(n>m){
			a[n][m+2]='#';
			for(int i=n+2;i<B;i++) a[i][m+1]='#';
			solve(n+1,m+2,k>>1);
		} 
		else{
			a[n+2][m]='#';
			for(int i=m+2;i<B;i++) a[n+1][i]='#';
			solve(n+2,m+1,k>>1);
		}
	}
	else a[n+2][m]=a[n][m+2]='#',solve(n+1,m+1,k/2);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>k;
	if(!k) return cout<<"2\n.#\n##\n",0;
	for(int i=1;i<=B;i++)
		for(int j=1;j<=B;j++)
			a[i][j]='.';
	solve(1,1,k);
	cout<<B<<'\n';
	for(int i=1;i<=B;i++,cout<<'\n')
		for(int j=1;j<=B;j++)
			cout<<a[i][j];
	return 0;
}
```
