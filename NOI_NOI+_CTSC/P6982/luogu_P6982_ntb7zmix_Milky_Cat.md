神秘题目。

显然除了 $\dfrac{n}{2}$ 其他情况都是抓瞎，肯定没法做这个题，只能靠 $\dfrac{n}{2}$ 了。

随机一个字符串，容易发现，对了 $\dfrac{n}{2}$ 个的概率大约为 $\dfrac{n!}{(\dfrac{n}{2}!)^2 2^n}$。把 $n=1000$ 代进去算一下发现概率相当高，期望远远小于 $500$ 次。

然后考虑有了 $\dfrac{n}{2}$ 个怎么做。容易发现，同时翻转两个，如果还是 $\dfrac{n}{2}$ 一定一对一错，否则都对或都错。所以每个和 $1$ 一起改一下，最后枚举 $1$ 对和 $1$ 错两种情况判断就可以了。这一部分是 $n-1+2=n+1$ 次。

那么，前面跑个 $490$ 多次就好了，可以轻松通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[10005], F[10005];
string s;
char flip(char ch){
	if (ch == '0')
		return '1';
	else
		return '0';
}
int dodoco(string s){
	cout << s << "\n";
	cout.flush();
	int x;
	cin >> x;
	return x;
}
void confine(int n){
	mt19937 eng(time(0));
	for (int i = 1; i <= n; i++)
		a[i] = i;
	for (int i = 1; i <= 498; i++){
		s.resize(n);
        for (int j = 0; j < n; j++)
            s[j] = ('0' + eng() % 2);
		int p = dodoco(s);
		if (p == n / 2){
			break;
		}else if (p == n)
			return;
	}
	s[0] = flip(s[0]);
	for (int i = 1; i < n; i++){
		s[i] = flip(s[i]);
		if (dodoco(s) == n / 2)
			F[i] = 1;
		else
			F[i] = 0;
		s[i] = flip(s[i]);
	}
	s[0] = flip(s[0]);
	for (int i = 0; i < n; i++)
		if (F[i])
			s[i] = flip(s[i]);
	if (dodoco(s) == n)
		return;
	for (int i = 0; i < n; i++)
		s[i] = flip(s[i]);
	if (dodoco(s) == n)
		return;
}
int main(){
	int N;
	cin >> N;
	confine(N);
}
```
