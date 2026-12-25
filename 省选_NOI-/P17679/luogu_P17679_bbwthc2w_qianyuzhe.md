## 题目分析

请注意本文中变量和字面量的区别。

设字母 $a,b$ 间的距离为 $\operatorname{dis}(a,b)$。

考虑图论建模，大概可以转化为恰好经过 $k$ 条边的最短路问题。设 $r_{i,j}$ 表示到 $i$ 恰好经过 $j$ 条边的最短路。

对于每个单词，设其首字母为 $a$，末字母为 $b$，我们令 $r_{b,1}\gets\min(r_{b,1},\operatorname{dis}_{a,b})$。然后枚举 $i\in[\texttt{a},\texttt{z}$]，连边 $i\xrightarrow{\operatorname{dis}(i,a)+\operatorname{dis}(a,b)}b$。

这样就变成板子了，用 $(\min,+)$ 矩阵快速幂算一下再取最值即可。

时间复杂度 $\mathcal O(n|\Sigma|+|\Sigma|^3\log k)$。

## 代码

实际实现时 $r$ 的定义略有不同。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
long long n,k,d,i,j,m=LLONG_MAX,x[26],y[26],r[26][26],w[26][26];
string t,s[100005];
void mul(long long a[][26],long long b[][26]){
	long long i,j,k,c[26][26];
	for(i=0;i<26;i++){
		for(j=0;j<26;j++){
			c[i][j]=m/2;
			for(k=0;k<26;k++)c[i][j]=min(c[i][j],a[i][k]+b[k][j]);
		}
	}
	memcpy(a,c,sizeof c);
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>k;
	for(i=0;i<n;i++)cin>>s[i];
	cin>>t;
	for(i=0;i<9;i++){
		x[t[i]-97]=0;
		y[t[i]-97]=i;
	}
	cin>>t;
	for(i=0;i<9;i++){
		x[t[i]-97]=1;
		y[t[i]-97]=i;
	}
	cin>>t;
	for(i=0;i<4;i++){
		x[t[i]-97]=2;
		y[t[i]-97]=i;
	}
	cin>>t;
	for(i=0;i<4;i++){
		x[t[i]-97]=2;
		y[t[i]-97]=i+5;
	}
	memset(r,0x3f,sizeof r);
	memset(w,0x3f,sizeof w);
	for(i=0;i<n;i++){
		d=0;
		for(j=1;j<s[i].size();j++)d+=abs(x[s[i][j]-97]-x[s[i][j-1]-97])+abs(y[s[i][j]-97]-y[s[i][j-1]-97]);
		r[s[i][0]-97][s[i].back()-97]=min(r[s[i][0]-97][s[i].back()-97],d);
		for(j=0;j<26;j++)w[j][s[i].back()-97]=min(w[j][s[i].back()-97],d+abs(x[j]-x[s[i][0]-97])+abs(y[j]-y[s[i][0]-97]));
	}
	for(k--;k;k>>=1){
		if(k&1)mul(r,w);
		mul(w,w);
	}
	for(i=0;i<26;i++)for(j=0;j<26;j++)m=min(m,r[i][j]);
	cout<<m;
}
```
