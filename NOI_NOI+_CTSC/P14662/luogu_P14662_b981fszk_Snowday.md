[搭配博客食用更佳](https://blog.csdn.net/2509_93020071/article/details/155857771?sharetype=blogdetail&sharerId=155857771&sharerefer=PC&sharesource=2509_93020071&spm=1011.2480.3001.8118)

题意：定义每个点的权值为其相邻的所有点的编号异或和，要求构造一个图，使得每个点的权值都相等。

首先有一个非常重要的性质，就是前缀异或值的规律

定义 $f[n]$ 表示 $[1,n]$ 的异或和，即 $n$ 的前缀异或和，那么有

$f(n)=\begin{cases} n & n \equiv 0 \pmod4 \\ 1 & n \equiv 1\pmod4\\ n+1 & n \equiv 2\pmod4\\ 0 & n \equiv 3\pmod4 \end{cases}\\$

所以我们考虑对 $n\pmod4$ 的值进行分讨。

首先判一下无解：假设 $n$ 为 $2$ 的整数次幂，那么考虑所有连向 $n$ 的点，它们的权值中一定包括 $n$ 的二进制最高位的 $1$，而n的权值一定不包括这个 $1$，因为 $n$ 是 $2$ 的整数次幂，只有它有最高位的 $1$，而别的数都没有。所以 $n$ 的权值一定和任何一个点的权值都不相同，故无解。

然后我们分讨

#### $n\bmod4==1$

此时前缀异或和为 $1$，我们考虑把这个图分成三个部分，即“三分图”。每个部分自身没有连边，而每个点都与其他部分的所有点连边。这样，我们只需要保证每个部分内部的异或和都为 $1$ 即可。

之所以整张图的异或和就是 $n$ 的前缀异或和，是因为我们这样构造的情况下，相当于把整个图缩成 $3$ 个点，每个大点内包含若干小点，这样整张图的异或和就是它们两两连边之后每个大点的异或值了，自然也就是 $n$ 的前缀异或和。

容易想到让 $1$ 自己一个组别。然后因为 $n$ 的二进制最后两位是 $01$，所以 $n-1$ 的二进制最后两位一定是 $00$，它们前面的二进制位都一样，异或完就只剩下 $1$ 了。所以把 $n$ 和 $n-1$ 划为一组。

最后一组就是剩下的其他点。因为整张图的异或和为 $1$，这两个部分的异或值都为 $1$，所以剩下的这个部分的异或值一定也是 $1$。

#### $n\bmod4==2$

此时前缀异或和为 $n+1$，于是我们考虑如何才能让每个部分都凑出来 $n+1$。首先 $n$ 的二进制后两位是 $10$，而 $n-1$ 的二进制后两位是 $01$。而我们敏锐地发现，只要把 $1$ 划给 $n$，把 $2$ 划给 $n-1$，这样这两组的异或值都为 $n+1$，剩下的一组也是 $n+1$。其实我们发现 $n=2$ 是无解的，因为 $n=2$ 的话没有办法把 $2$ 划给 $n$ 这组，所以无解。

#### $n\bmod4==3$

此时前缀异或和为 $0$，这是最简单的情况，我们无需凑三分图。因为整张图的异或和为 $0$，任意选一个点单独一组，剩下的点一组，假设选出的数为 $x$，这样的话每个部分异或值均为 $x$，一个菊花图即可。

#### $n\bmod4==0$

此时前缀异或和为 $n$，容易想到让 $n$ 单独一组。然后我们把 $n$ 二进制分解一下，$n$ 的每一位 $1$ 用  $2^k$ 来凑。这样我们把这些凑出来的数划为一组，它们二进制下只有一个 $1$，并且和为 $n$，自然异或和为 $n$。剩下的划一组即可。

我们发现除 $2$ 之外不合法的情况 $n$ 都满足这个条件，因为我们发现无法用若干个 $2^i$ 来凑出 $n$。

代码如下

```cpp
#include<bits/stdc++.h>
using namespace std;

#define _for(i,a,b) for(int i = a ; i <= b ; i ++)
#define for_(i,a,b) for(int i = a ; i >= b ; i --)
#define ls k << 1
#define rs k << 1 | 1
#define inf 0x3f3f3f3f
int n;
const int maxn = 1e6 + 10;
int tmp[maxn];
int lowbit(int x){
	return x & (- x);
}
void init(){
	int res = 1;
	do{
		tmp[res] = 1;
		res <<= 1;
	}while(res < maxn);//标记2^i 
}
int vis[105];
void solve(){
	memset(vis,0,sizeof vis);
	vector<int>v[4];
	if(n % 4 == 1) {
		v[1].push_back(1);
		v[2].push_back(n);
		v[2].push_back(n - 1);
		_for(i , 2 , n - 2) v[3].push_back(i);
		//1一组，n和n-1一组，其他一组 
	}
	else if(n % 4 == 2){
		v[1].push_back(n);
		v[1].push_back(1);
		v[2].push_back(2);
		v[2].push_back(n - 1);
		_for(i , 3 , n - 2) v[3].push_back(i); 
		//n和1一组，n-1和2一组，其他一组 
	}
	else {
		v[1].push_back(n);
		int x = n;
		while(x){
			int p = lowbit(x);
			vis[p] = 1;
			v[2].push_back(p);
			x -= p;
		}
		_for(i , 1 , n - 1){
			if(vis[i] == 0) v[3].push_back(i);
		}
		//n一组，2^i凑出的n一组，其他的一组 
	}
	int cnt = v[1].size() * v[2].size() + v[1].size() * v[3].size() + v[2].size() * v[3].size();//边数 
	cout << cnt << '\n';
	for(auto itr:v[1]) {
		for(auto itr2:v[2]) cout << itr << ' ' << itr2 << '\n';
	}
	for(auto itr:v[1]) {
		for(auto itr2:v[3]) cout << itr << ' ' << itr2 << '\n';
	}
	for(auto itr:v[2]) {
		for(auto itr2:v[3]) cout << itr << ' ' << itr2 << '\n';
	}
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T;
	cin >> T;
	init();
	while(T --){
		cin >> n;
		if(n == 1) cout << 0 << '\n';
		else if(tmp[n]) {
			cout << -1 << '\n';
			continue;
		}
		else if(n % 4 == 3) {
			cout << n  - 1 << endl;
			_for(i , 1 , n - 1) cout << i << ' ' << n << endl;
			//菊花图 
		}
		else solve();
	}
	return 0;
}
```
