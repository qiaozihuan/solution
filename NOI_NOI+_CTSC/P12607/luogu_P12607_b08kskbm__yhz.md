考虑每次走的方向分别为 $x_1,x_2,\dots x_d\in\{0,1,2\}$，拆贡献可以得到 $k$ 为以下三进制的和：
$$
\begin{matrix}
&&&&&x_d
\\+&&&&x_{d-1}&x_{d-1}
\\\vdots&&&&\vdots&\vdots
\\+&&x_2&\cdots&x_2&x_2
\\+&x_1&x_1&\cdots&x_1&x_1
\\=&s_1&s_2&\cdots&s_{d-1}&s_d
\end{matrix}
$$
考虑**从高到低**数位dp。记 $f_{i,j,k}$ 为已经放了 $x_1\sim x_i,\ \sum_{p=1}^ix_p=j$，第 $i+1$ 位向第 $i$ 位有 $k$ 次进位。

答案为 $\sum_{i=0}^{2d}f_{n,i,0}$。

对于转移，枚举 $x_i$ 放什么即可。设 $x_i=o$ ，若第 $i$ 位的结果为符合输入的字符串，有转移 $f_{i,j,k}\gets f_{i-1,j-o,(k+j)/3}$。

考虑优化，可以发现对于固定的 $i,j$，有用的 $k$ 的范围只有 $3$。于是状态数减少到了 $O(d^2)$。

时间复杂度 $O(d^2)$。

:::success[code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll _=1e9+7;
ll _3[]={1,3,9,27,81,243,729,2187};
ll get(ll n,ll k){
	if(!k||!n)return 0;
	if(n>7)return (k-1)/2;
	ll p=_3[n];
	return k*(p-1)/2/p;
}
string s;ll n,f[2][4005][3]={1}; 
int main(){
	cin>>n>>s;s=" "+s+" ";
	F(i,1,n)F(j,0,i*2)F(k,0,2){
		if(!j&&!k)memset(f[i&1],0,sizeof f[0]);
		ll z=get(n-i,j)+k,w=0;//z:下一位实际进位
		F(o,0,2)//o:这一位放的值 
			if(o<=j&&(s[i]=='?'||(z+j/**/)%3==s[i]-'0'))
				w+=f[i&1^1][j-o][(z+j/**/)/3-get(n-i+1,j-o)];
		f[i&1][j][k]=w%_;
	}
	ll w=0;F(i,0,n*2)w+=f[n&1][i][0];cout<<w%_;
	return 0;
}
```
:::
