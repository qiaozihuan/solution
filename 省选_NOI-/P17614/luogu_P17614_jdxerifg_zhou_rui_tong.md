## 题意
在所有长度为 $N$，只用前 $M$ 个小写字母的字符串中，计算最长回文子串长度的最小值 $L$，输出最长回文子串长度恰好为 $L$ 的字符串个数。

## 思路
回文串可以由中心向外扩展，而中心要么是长度为二的回文串，或长度为三的回文串。所以，只要不存在长度为二或三的回文串，则 $L=1$。

对于 $M \ge 3$，在填第 $i$ 位时，只要 $s_i \ne s_{i-1}$ 且 $s_i \ne s_{i-2}$，$L=1$。

第一位有 $M$ 种方案，第二位 $M-1$，此后都为 $M-2$。总方案数为 $M \times (M-1) \times (M-2)^{N-2}$。

对于 $M=1$，只有一种方案。

对于 $M=2$，$N$ 较小时可以暴力，$N$ 较大时可以按形如 `010011010011010011010011010011010011010011010011010011010011` 的方式构造，$L=4$。

在此基础上可以对暴力优化进行打表找规律。

:::success[打表代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int a[1000000],n,u,s,v;
bool p;
void aa(int x,int v){
	if(v>4)return ;
	if(x>n){
		if(v==u)s++;
		if(v<u){
			u=v;
			s=1;
		}
		return ;
	}
	a[x]=1;
	for(int i=1;i<=x;i++){
		p=0;
		for(int j=0;i+j<x-j;j++){
			if(a[i+j]!=a[x-j]){
				p=1;
				break;
			}
		}
		if(!p){
			aa(x+1,max(v,x-i+1));
			break;
		}
	}
	a[x]=0;
	for(int i=1;i<=x;i++){
		p=0;
		for(int j=0;i+j<x-j;j++){
			if(a[i+j]!=a[x-j]){
				p=1;
				break;
			}
		}
		if(!p){
			aa(x+1,max(v,x-i+1));
			break;
		}
	}
	return ;
}
int main(){
	for(n=1;;n++){
		s=0;u=1e6;
		aa(1,0);
		cout<<s<<" ";
	}
	return 0;
}
```
:::

找到规律后加上 $M=1$ 和 $M \ge 3$ 的情况，$N=1$ 的特判。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll g,n,m,mod=1e9+7;
ll aa(ll a,int n){
	if(n==0)return 1;
	if(n==1)return a;
	ll x=aa(a,n/2);
	if(n&1)return x*x%mod*a%mod;
	else return x*x%mod;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>g;
	while(g--){
		cin>>n>>m;
		if(n==1){
			cout<<m<<"\n";
			continue;
		}
		if(m==1)cout<<"1\n";
		if(m==2){
			if(n==1)cout<<"2\n";
			if(n==2)cout<<"2\n";
			if(n==3)cout<<"4\n";
			if(n==4)cout<<"2\n";
			if(n==5)cout<<"12\n";
			if(n==6)cout<<"8\n";
			if(n==7)cout<<"4\n";
			if(n==8)cout<<"2\n";
			if(n>=9){
				if(n%6==3||n%6==1||n%6==2)cout<<"32\n";
				if(n%6==4||n%6==0)cout<<"34\n";
				if(n%6==5)cout<<"36\n";
			}
		}
		if(m>=3)cout<<m*(m-1)%mod*aa(m-2,n-2)%mod<<"\n";
	}
	return 0;
}
```
