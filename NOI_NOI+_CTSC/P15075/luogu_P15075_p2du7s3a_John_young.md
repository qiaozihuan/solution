这是本蒟蒻第一篇题解！

一道~~看似~~简单~~但本蒟蒻看不出来~~的题。

题目大意：给出一个排列，与原排列改动最小的错位排列中，字典序第 $k$ 小的排列。

注意到当 $n$ 为偶数的时候，给每个奇数加一，每个偶数减一，这肯定是一组最优解，并且是唯一一组最优解，所以 $k>1$ 时输出 $-1$，$k=1$ 时变换一下输出即可。

考虑 $n$ 为奇数的情况，我们考虑每个数会变成哪个数，最少的改变数量不可能是 $n$，但是我们对 $1,2...,n-1,n$ 中连续的三个数顺时针或者逆时针旋转一位，其他的还是相邻的数变换（如 $1,2,3,4,5,6,7$ 变为 $2,1,4,3,6,7,5$ 或 $2,1,4,3,7,5,6$），可以做到改变数量为 $n+1$，这一定是最少的。

（下文所说的“三元组”表示旋转变换的三个数，因为本蒟蒻觉得这么说好听点）

这些三元组的开头的位置必须为奇数，否则前后就不能和相邻的数变换了（比如 $1,2,3,4,5$ 变换时不能变换 $2,3,4$，否则 $1$ 和 $5$ 就无法变换）。所以三元组有 $\frac{n-1}2$ 组，每组可以顺时针逆时针变换，所以一共有 $n-1$ 种变换方式，当 $k>n-1$ 时输出 $-1$ 即可。

怎么求第 $k$ 小的呢？我们把每一种变换的信息作为一个 pair 存起来，存三元组开头位置和旋转方向，使用 nth_element 寻找字典序第 $k$ 小。

比较两个 pair 时，这两种变换不同的只有两个三元组和它们之间的数。我们在每次比较的时候只需要比较这些位置在原排列中位置最靠前的那个，再往后比较。对于二者之间的数，开个 st 表找一下区间内在原数列中最靠前的即可。

（容易证明这最多 $7$ 个位置当中一定有两种变换不相同的位置，简单写几个就能发现了）

代码（本蒟蒻马蜂不是很好……）：
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int read(){
	int a = getchar();
	while (a < 48 || a > 57)a = getchar();
	int ans = 0;
	while (a >= 48 && a <= 57){
		ans = (ans << 3) + (ans << 1) + (a ^ 48);
		a = getchar();
	}
	return ans;
}
int st[200010][20], lg[200010];
int id[200010][20];  //id表示最小值所在位置
int query(int l, int r){
	int len = r - l + 1;
	int g = lg[len];
	int ans = min(st[l][g], st[r - (1 << g) + 1][g]);
	return (ans == st[l][g] ? id[l][g] : id[r - (1 << g) + 1][g]);
}
int get_num(pair <int, int> a, int x){
    //获取一个变换的第x位的位置，first表示变换的三元组中的第一个数位置，t表示变换方向
	int p = a.first, t = a.second;
	if (x < p)return ((x + 1) ^ 1) - 1;                     //在三元组之前
	if (t && x < p + 3)return (x == p + 2 ? p : x + 1);     //在三元组之中
	if (!t && x < p + 3)return (x == p ? p + 2 : x - 1);
	return (x ^ 1);                                         //在三元组之后
}
bool cmp2(int a, int b){return st[a][0] < st[b][0];}        //st[i][0]存的是第i位在原排列中的位置
bool cmp(pair<int, int> a, pair<int, int> b){
	vector <int> v;
	if (a.first + 3 < b.first)v.push_back(query(a.first + 3, b.first - 1));
	if (b.first + 3 < a.first)v.push_back(query(b.first + 3, a.first - 1));  //处理两者之间的数
	for (int i = a.first; i < a.first + 3; i++)v.push_back(i);
	for (int i = b.first; i < b.first + 3; i++)v.push_back(i);  //处理两个pair变换三元组
	sort(v.begin(), v.end(), cmp2);
	v.erase(unique(v.begin(), v.end()), v.end());
	for (int i : v){
		int A = get_num(a, i), B = get_num(b, i);              //比较这些位置数的大小
		if (A != B)return A < B;
	}
}
int main(){
    for (int i = 2; i <= 2e5; i++)lg[i] = lg[i / 2] + 1;
    for (int T = read(); T; T--){
    	int n = read(), k = read();
    	vector <int> a(1);
    	for (int i = 1; i <= n; i++)a.push_back(read()), st[a[i]][0] = i, id[a[i]][0] = a[i];
    	if (n % 2 == 0){
    		if (k == 1) for (int i = 1; i <= n; i++)cout << ((a[i] + 1) ^ 1) - 1 << ' ';
    		else cout << -1;
            cout << endl;
    		continue;
    	}
    	if (k >= n){
    		cout << -1 << endl;
    		continue;
    	}
    	vector <pair<int, int> > v;        //存所有的变换
    	for (int i = 1; i <= n - 2; i += 2)v.push_back({i, 0}), v.push_back({i, 1});
    	for (int j = 1; j <= lg[n]; j++){
    		for (int i = 1; i + (1 << j) - 1 <= n; i++){
    			st[i][j] = min(st[i][j - 1], st[i + (1 << (j - 1))][j - 1]);
    			id[i][j] = (st[i][j] == st[i][j - 1] ? id[i][j - 1] : id[i + (1 << (j - 1))][j - 1]);
                //st存区间最小值，id存最小值所在位置
    		}
    	}
    	nth_element(v.begin(), v.begin() + k - 1, v.end(), cmp);
        //algorithm库里面的，可以求第k小
    	for (int i = 1; i <= n; i++)cout << get_num(v[k - 1], a[i]) << ' ';
        cout << endl;
    }
	return 0;
}

```
