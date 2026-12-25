啥阴呐，$O(n^2\log m)$ 最大点 580ms 过了。

这里用 $0$ 到 $n-1$ 表示 $1$ 到 $n$。

先想到最简单的 dp，令 $f_{i,j}$ 表示第 $i$ 次传给第 $j$ 个人的方法数。显然有 $f_{i,j}=f_{i-1,(j+n-1)\bmod n}+f_{i-1,(j+1)\bmod n}$。然后 $O(nm)$ 会直接 T 飞。

随后我们考虑把 $f_i$ 表示为生成函数 $F_i(x)=f_{i,0}+f_{i,1}x+f_{i,2}x^2+\cdots+f_{i,n-1}x^{n-1}$。这是一个**循环卷积**的形式（具体我也不太清楚，不过很好理解，只是次数在模意义下而已）。把转移柿子改写一下：$F_i(x)=xF_{i-1}(x)+\frac{F_{i-1}(x)}{x}=(x+\frac{1}{x})F_{i-1}(x)=(x+x^{n-1})F_{i-1}(x)$。我们惊奇地发现 $F_i(x)$ 其实就是 $(x+x^{n-1})^i$。于是我们需要求的就是 $(x+x^{n-1})^m$ 的 0 次项系数。

于是可以 NTT，但是模数居然是 1e9+7！！可是我不会 MTT 啊……只能 $O(n^2 \log m)$ 暴力多项式乘法套个多项式快速幂然后卡卡常了。

于是我简单写了一下，获得 44 pts：

```cpp
void mul(vector<int>& A,vector<int> B){
	vector<int>C;
	C.resize(n);
	for(int i=0;i<n;i++){
		for(int j=0;j<n;j++){
			C[(i+j)%n]+=A[i]*B[j]%P;
			C[(i+j)%n]%=P;
		}
	}
	A=C;
}
```

然后我想到不用每次都直接 `(i+j)%n`，可以分开遍历 `j` 随后分别用 `i+j` 和 `i+j-n` 表示，这样可以有效减少模运算的次数，于是居然直接拿到了 80 pts：

```cpp
void mul(vector<int>& A,vector<int> B){
	vector<int>C;
	C.resize(n);
	for(int i=0;i<n;i++){
		for(int j=0;j<n-i;j++){
			C[i+j]+=A[i]*B[j]%P;
			C[i+j]%=P;
		}
		for(int j=n-i;j<n;j++){
			C[i+j-n]+=A[i]*B[j]%P;
			C[i+j-n]%=P;
		}
	}
	A=C;
}
```

这说明我们减少模运算次数的策略是正确的，于是我们干脆中间不用模运算了，直接用 `__int128` 存，最后再统一取模。

然后我们就可以速通此题了，代码不到 600B，只能说过于简洁：

```cpp
#include<bits/stdc++.h>
#define int  long long
using namespace std;
int n,m;
const int P=1e9+7;
void mul(vector<int>& A,vector<int> B){
	vector<__int128>C;
	vector<int>D;
	C.resize(n);
	for(int i=0;i<n;i++){
		for(int j=0;j<n-i;j++)C[i+j]+=A[i]*B[j];
		for(int j=n-i;j<n;j++)C[i+j-n]+=A[i]*B[j];
	}
	for(int i=0;i<n;i++)C[i]%=P,D.push_back(C[i]);
	A=D;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	vector<int>a,s;
	a.resize(n),s.resize(n);
	a[1]=a[n-1]=1;
	s[0]=1;
	for(;m;m>>=1){
		if(m&1)mul(s,a);
		mul(a,a);
	}
	cout<<s[0];
    return 0;
}
```
