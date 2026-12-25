首先注意到一共有 $k$ 个人，所以每个人的获胜概率都应该是 $\frac{1}{k}$。

考虑对于固定的 $k$，至少需要多少个面数。

考虑最大的面数 $n$，钦定它在第 $1$ 颗骰子里。显然只要第 $1$ 颗骰子投到 $n$ 就直接赢，所以这颗骰子至少要有 $k$ 面。注意到第 $1$ 颗骰子分配面数完成后，获胜概率必然是 $\frac{1}{k}$，那么可以直接把第 $1$ 颗骰子撇了，剩下的 $k-1$ 颗骰子变成了一个规模更小的同等问题（获胜概率需相等）。所以类似地，每次取剩余最大面数，可得剩下 $x$ 颗骰子时，必有一颗骰子有至少 $x$ 面。于是固定的 $k$，至少需要 $\frac{k(k+1)}{2}$ 个面数。

接下来考虑如何构造。延续刚才的思想，对于剩下 $x$ 颗骰子的情况，我们取出一个当前的最大面数，然后搭配上 $x-1$ 个最小的面数，这样有 $\frac{1}{x}$ 的概率抽中最大面数获胜，$\frac{x-1}{x}$ 的概率抽中剩余的小面数必败，符合题意。接下来剩余面数必然构成一个区间，继续递归下去即可。对于最后一个骰子，将区间内所有面数归给它即可。

注意到此构造方式除了最后一个骰子共使用了 $\frac{k(k+1)}{2} - 1$ 个面数，所以如果存在一组解，那么到最后一定会剩下至少一个面数。

时间复杂度 $\mathcal O(n)$。

```cpp
#include<iostream>
#include<vector>
using namespace std;
const int maxn = 1e6 + 5;
int n, k;
vector <int> v[maxn];
void solve(int x, int l, int r){
	if(x == 1){
		for(int i = l; i <= r; ++i) v[x].push_back(i);
		return;
	}
	for(int i = l; i <= l + x - 2; ++i) v[x].push_back(i);
	l += x - 1;
	v[x].push_back(r);
	r--;
	solve(x - 1, l, r);
}
int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> k >> n;
	if(n < k * (k + 1) / 2){
		cout << "NO";
		return 0;
	}
	solve(k, 1, n);
	for(int i = 1; i <= k; ++i){
		cout << v[i].size() << ' ';
		for(int j : v[i]) cout << j << ' ';
		cout << '\n';
	}
	return 0;
}

```
