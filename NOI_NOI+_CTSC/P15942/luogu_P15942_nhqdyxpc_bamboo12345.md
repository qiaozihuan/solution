题意：这是一道通信题。

现在有两个人 A 和 B，游戏开始时，会给 A 一个长度为 $L$ 的由 AB 构成的字符串，然后 A 需要返回一个 $N$ 大小的 01 矩阵。然后裁判会对这个矩阵中的一条路径全部取反并将矩阵交给 B。B 可以通过这个给出的矩阵去还原原本的字符串。A 和 B 可以提前商讨策略，求一种方式使得游戏胜利。$N=8,L\le 51$。

做法：

观察到这个 $L$ 非常大，刚好就是 $51=8^2-2\times 8+3$，说明我们大概只能有很少的位是没用的。

一般对于这种给出一个信息被修改之后再传回来，我们可以考虑设置校验码的方式，我们可以通过校验码去尝试还原路径。一开始我的想法是你对于每行每列去记录一个校验码为每行每列填数的异或和，其他的按顺序填进去，但是这样是比较错的，你发现有些路径是区分不了的。比如 $(1,1)\to (8,1)\to (8,8)$ 和 $(1,1)\to (1,8)\to (8,8)$ 就无法按照这种方式区分。

我们考虑这个做法的问题在哪里，我们还是想要对每一个位置的下一步有一个唯一的刻画，但是我不知道一行或者一列经过多少次，只知道奇偶性是没有特别大用的，需要一些数值上的限制才方便。我们发现一个很好的事情：如果我们考虑副对角线，那么每条对角线只会被经过一次。这很好的一点就是我们确切知道他只走了一次。那么我们考虑把 $(2,1)\to (8,1)\to (8,7)$ 这 $13$ 个位置拉出来，每个要求这一副对角线上列坐标和他的列坐标模二同余的那些位置填入矩阵的数异或和为 $0$，那么当我拿到这个矩阵，把校验码所校验出来的那些位置算一遍异或和是不是 $0$，如果不是，那么必须经过这些点中的其中一个，否则不能经过。因为我们对于一个点 $(x,y)$，往下一条对角线走的两个点一定在上面的分类中是两类的，所以一定确认我下一步往哪里走，直接还原就可以了。

代码：

```
#include <bits/stdc++.h>
#include "Azzurro.h"
#include "Bordeaux.h"
using namespace std;
const int maxn = 10;
vector<vector<int> > a;
int n;
std::vector<std::vector<int>> Azzurro(int N, int L, std::string S) {
	//cout << "asdlgksajg " << endl;
	n = N;
	a.clear();
	vector<int> t;
	for (int i = 0; i < 8; i++)
		t.push_back(0);
	for (int i = 0; i < 8; i++)
		a.push_back(t);
	while(S.size() < 51)
		S += 'A';
	S = ' ' + S;
	int tot = 0;
	for (int i = 0; i < 8 - 1; i++)
		for (int j = 1; j < 8; j++)
			a[i][j] = S[++tot] - 'A';
	a[0][0] = S[++tot] - 'A';
	a[8 - 1][8 - 1] = S[++tot] - 'A';
	for (int i = 1; i < n; i++) {
		int x = i - 2, y = 0 + 2, nw = 0;
		while(x >= 0 && y < n) {
			nw ^= a[x][y];
			x -= 2, y += 2;
		}
		a[i][0] = nw;
	}
	for (int i = 1; i < n - 1; i++) {
		int x = n - 1 - 2, y = i + 2, nw = 0;
		while(x >= 0 && y < n) {
			nw ^= a[x][y];
			x -= 2, y += 2;
		}
	//	cout << n - 1 << "adf" << " " << a[n - 1][2] << endl;
		a[n - 1][i] = nw;
	}
//	cout << "asdf" << endl;
//	for (int i = 0; i < N; i++)
//		for (int j = 0; j < N; j++)
//			cout << a[i][j] << (j == N - 1 ? '\n' : ' ');
	return a;
}
std::string Bordeaux(int N, int L, std::vector<std::vector<int>> T) {
	n = N;
//	cout << L << endl;
//	for (int i = 0; i < N; i++)
//		for (int j = 0; j < N; j++)
//			cout << T[i][j] << (j == N - 1 ? '\n' : ' ');
	string s;
	int xx = 0, yy = 0; T[0][0] ^= 1;
	for (int i = 1; i < n; i++) {
		int x = i - 2, y = 0 + 2, nw = T[i][0];
	//	cout << x << " " << y << endl;
		while(x >= 0 && y < n) {
			nw ^= T[x][y];
	//		cout << x << " " << y << endl;
			x -= 2, y += 2;
		}
		if(nw) {
			if(yy % 2)
				yy++;
			else
				xx++;
		}
		else {
		//	cout << xx << " " << yy << endl;
			if(yy % 2)
				xx++;
			else
				yy++;
		}
	//	cout << xx << " "<< yy << " " << nw << endl;
		T[xx][yy] ^= 1;
	}
//	cout << "adsf" << endl;
	for (int i = 1; i < n - 1; i++) {
		int x = n - 1 - 2, y = i + 2, nw = T[n - 1][i];
		while(x >= 0 && y < n) {
			nw ^= T[x][y];
			x -= 2, y += 2;
		}
	//	cout << i << endl;
		if(nw) {
			if(yy % 2 != i % 2)
				yy++;
			else
				xx++;
		}
		else {
			if(yy % 2 != i % 2)
				xx++;
			else
				yy++;
		}
		//cout << xx << " " << yy << " " << nw << endl;
		T[xx][yy] ^= 1;
	}
	T[n - 1][n - 1] ^= 1;
	for (int i = 0; i < n - 1; i++)
		for (int j = 1; j < n; j++)
			s += char(T[i][j] + 'A');
	s += char(T[0][0] + 'A'), s += char(T[n - 1][n - 1] + 'A');
	while(s.size() > L)
		s.erase(s.size() - 1, 1);
//	cout << s << endl;
	return s;
} 
```
