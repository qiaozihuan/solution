据观察，$k$ 的值永远都为 $m+1$，即 $k$ 不会因为你使用了一张亵渎而减少。

观察题目，发现一次亵渎能击杀从当前到下一个 $a_i$ 之前的所有怪物（即连续的怪物）。然后对于每个怪物（假设其血量为 $j$），它能带来 $j^k$ 的收益。由于每次亵渎又会杀掉 $a_i$ 之前的所有怪物，所以每次计算亵渎时 $n$ 还需要减去 $a_i$。那么对于每一轮的亵渎，我们可以计算

$$
\left( \sum_{j=1}^{n} j^k - \sum_{j=i}^{m} a_j^k \right)
$$

来计算其收益。

再加上 $m$ 次亵渎，总收益为

$$
\sum_{i=1}^{m} \left( \sum_{j=1}^{n-a_i} j^k - \sum_{j=1}^{m} a_i^k \right)
$$

即为所求。

那么式子列出来后，第一层循环和第二层循环中的 $m$ 很小，不需要考虑优化，但 $n$ 非常大，因此如何计算 $\sum_{j=1}^{n-a_i} j^k$ 呢？

将上述问题写成更一般的形式：

$$
\sum_{i=1}^{n} i^k
$$

我们可以发现这是一个关于 $n$ 的 $k+1$ 次多项式。可以通过拉格朗日插值法来求解，具体公式如下：

$$
\sum_{i=1}^{k} \prod_{j \neq i}^{n} \frac{x - x_j}{x_i - x_j}
$$

其中 $n$ 很大，我们不希望直接计算，而 $k$ 较小，可以接受。

选择插值点时，可以选择等差数列 $a + i \cdot d$，这样可以将式子简化：

$$
\prod_{j \neq i} \frac{x - x_j}{(i-j) \cdot d}
$$

然后提出 $d$：

$$
\prod_{j \neq i} (i-j) = (-1)^i \cdot i! \cdot (k-i)!
$$

剩余部分为

$$
\prod_{j \neq i} (x - x_j) = \prod_{j<i} (x - x_j) \cdot \prod_{j>i} (x - x_j)
$$

预处理前后缀积与阶乘即可。

在代码实现中，需要注意对输入的数据进行排序，以确保计算的正确性。
```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define int long long

//一步一小模三步一大模 :) 

using namespace std;

const int N = 1e6 + 10;
const int emp = 1e9 + 7;
int mul_front[N], mul_back[N], factorial[N];
int n, k;

int n_, m_, t;
int m[N];

int mo(int a){
	if(a > 0) return a % emp;
	else return a % emp + emp;
}

void init(){//预处理
	mul_front[0] = 1;
	mul_back[k + 3] = 1;
	factorial[0] = 1;
	for(int i = 1; i <= k + 2; i++)
		mul_front[i] = mo(mul_front[i - 1] * mo(n - i));
	for(int i = k + 2; i >= 1; i--)
		mul_back[i] = mo(mul_back[i + 1] * mo(n - i));
	for(int i = 1; i <= k + 2; i++)
		factorial[i] = mo(factorial[i - 1] * i);
}

int pow(int a, int b){
	a = mo(a);
	b = mo(b);
	int mul = 1;
	while(b){
		if(b & 1) mul = mo(mul * a); 
		a = mo(a * a);
		b >>= 1;
	}
	mul = mo(mul);
	return mul;
}

int l(int j){
	int num = mo(((k + 2 - j) % 2 == 1 ? -1 : 1) * factorial[j - 1] * factorial[k + 2 - j]);
	int num2 = mo(mul_front[j - 1] * mul_back[j + 1]);
	int sum = mo(num2 * pow(num, emp - 2));
	return sum;
}

int f(){
	init();
	int sum = 0, ans = 0;
	for(int i = 1; i <= k + 2; i++){
		sum = mo(sum + pow(i, k));
		ans = mo(ans + mo(sum * l(i)));
	}	
	return ans;
} 

void act(){
	cin >> n_ >> m_;
	m[0] = 0;
	for(int i = 1; i <= m_; i++) cin >> m[i];
	
	sort(m, m + m_);
	
	int sum = 0;
	k = m_ + 1;
	
	for(int i = 0; i <= m_; i++){
		n = mo(n_ - m[i]);
		int num = f();
		num = mo(num);
		sum += num;
		sum = mo(sum);
		for(int j = i + 1; j <= m_; j++) sum = mo(sum - mo(pow(mo(m[j] - m[i]), m_ + 1))); 
		sum = mo(sum);
	} 
	cout << sum <<endl;
	return;
}

signed main(){
	cin >> t;
	for(int i = 0; i < t; i++) act();
	return 0;
}
```
