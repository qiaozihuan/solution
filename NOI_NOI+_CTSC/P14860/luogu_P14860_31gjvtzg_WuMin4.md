神秘。

## 思路

为防止与概率混淆，设第 $i$ 个模式串为 $A_i$。

设 $P'_i$ 表示能和模式串 $A_i$ 匹配，且不能和串 $A_{j}\pod{i<j\le n}$ 匹配的概率。则我们可以得到至少匹配一个串的概率 $P=\displaystyle\sum_{i=1}^n P'_i$。

证明是简单的，发现每种至少匹配一个串的情况都能和一个唯一的 $P'_i$ 对应。于是我们现在的问题便是如何求出 $P'_i$。

求出和 $A_i$ 匹配的概率是简单的，设非通配符的字符数量为 $cnt$，则概率为 $\dfrac{1}{4^{cnt}}$。

注意到题目给出的数据范围十分的小，并且给出了 $5\%$ 的相当大的容错，所以我们直接大胆使用随机取样估算不能匹配 $A_j$ 的概率，也就是将 $A_i$ 中的通配符替换为随机字符然后暴力判断即可。

时间复杂度 $O(Tnm^2)$，其中 $T$ 为随机取样的次数。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
mt19937 rnd(time(0));
int n,m;
string s[35],ss;
double ans;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(),cout.tie();
	cin>>n>>m;
	for(int i=1;i<=m;i++)
		cin>>s[i];
	for(int i=1;i<=m;i++){
		double p=1;
		ss="";
		for(char v:s[i]){
			ss+=v;
			if(v!='?') p*=0.25;
		}
		int cnt=0;
		for(int j=1;j<=1000;j++){
			ss="";
			for(char v:s[i]){
				if(v!='?') ss+=v;
				else ss+="AGCT"[rnd()%4];
			}
			bool flag2=0;
			for(int k=i+1;k<=m;k++){
				bool flag=0;
				for(int l=0;l<n;l++)
					if(s[k][l]!='?'&&ss[l]!=s[k][l]){
						flag=1;
						break;
					}
				if(!flag){
					flag2=1;
					break;
				}
			}
			if(!flag2) cnt++;
		}
		ans+=p*cnt/1000;
	}
	cout<<ans;
	return 0;
}
```
