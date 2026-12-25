### 前言

打表好啊打表好。

作为场上唯一写出来的题，写篇题解吧。

## 题意重述

给定 $n$、$m$，记 $G$ 为所有长度为 $n$ 且所用字符种类数不超过 $m$ 的字符串的集合。记 $l$ 为 $G$ 中字符串最长回文子串串长的最小值，求 $G$ 中最长回文子串串长为 $l$ 的字符串个数。

## 分析

考虑分类讨论。

1. $m = 1$ 时。此时 $\left| G \right| = 1$，即 $n$ 个 `a` 拼到一起。既然只有一个字符串，答案也就为 $1$ 了。
2. $m \geq 3$ 时。此时不难构造出 `abcabc...` 这种回文子串长为 $1$ 的构造。排列组合，第一位有 $n$ 种字符可填，第二位不与第一位重复，后面每一遍都不为其前两个字符，所以答案是：

$$
\begin{cases}
 m & n = 1 \\
 m(m-1)(m-2)^{n-2} & n\geq 2
\end{cases}
$$

3. $m = 2$ 时。这种情况我在场上想了 10min 没想出来，遂尝试打表观察规律。时间复杂度 $\Theta(n 2^n)$，使用暴力枚举 + manacher 实现。

:::info[打表]
```cpp
string tmp;
int cnt,minn,f[100];
int manacher(string t){
	...
	for(int i=1,r=1,pos=1;i<=t.length()*2+1;i++){
		if(i<=r) f[i]=min(f[2*pos-i],r-i+1);
		while(s[i+f[i]]==s[i-f[i]]) f[i]++;
		if(i+f[i]>r) r=i+f[i]-1,pos=i;
		mx=max(mx,f[i]-1);
	}//manacher
	return mx;
}
void dfs(int dep,int aim){
	if(dep==aim+1){
		int res=manacher(tmp);
		if(minn>res) minn=res,cnt=1;
		else if(minn==res) cnt++;
		return;
	}
  ...
}
int main(){
	for(int i=1;i<=30;i++){
		...
		dfs(1,i);
		cout<<i<<' '<<minn<<' '<<cnt<<'\n';
	}
	return 0;
}
```
:::

这段代码无法运行至结束，等待一会儿，其运行结果如下：

:::info[运行结果]
```
1 1 2
2 1 2
3 2 4
4 2 2
5 3 12
6 3 8
7 3 4
8 3 2
9 4 32
10 4 34
11 4 36
12 4 34
13 4 32
14 4 32
15 4 32
16 4 34
17 4 36
18 4 34
19 4 32
20 4 32
21 4 32
22 4 34
23 4 36
24 4 34
```
:::

~~然后发现规律直接打进代码里就能 AC 了~~

发现 $n \geq 9$ 时最小的最大回文长度似乎都是 $4$。尝试证明其。

首先，答案都相同，大概率是一个串不断重复，可以考虑构造这样一个串。

其次，观察到答案 $6$ 个一循环，猜测这个串的长度为 $6$。

但是我没有思维。所以用上面的代码再修改一下：

:::info[改一下]
将搜索部分改一下即可。

```cpp
void dfs(int dep,int aim){
	if(dep==aim+1){
		int res=manacher(tmp+tmp);
		...
	}
	...
}
```
:::

然后打完表，可以发现当 $6 \mid n$ 且 $n \geq 6$ 时，存在一些串使得其将自身拼接在自己后面后，最大回文子串长为 $4$。那么综上，这个不断重复的串长即为 $6$。这一步干完，就可以保证代码正确性了。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
constexpr int mod=1e9+7;
ll T,n,m,ans;
ll qpow(ll x,ll a){
	ll ret=1;
	while(a){
		if(a&1) ret=ret*x%mod;
		x=x*x%mod;
		a>>=1;
	}
	return ret;
}
void solve(){
	cin>>n>>m;
	if(m==1){
		cout<<1<<'\n';
		return;
	}
	if(m==2){
		if(n==1||n==2||n==4||n==8) cout<<2<<'\n';
		else if(n==3||n==7) cout<<4<<'\n';
		else if(n==6) cout<<8<<'\n';
		else if(n==5) cout<<12<<'\n';
		else{
			if(n%6==4||n%6==0) cout<<34<<'\n';
			else if(n%6==5) cout<<36<<'\n';
			else cout<<32<<'\n';
		}
		return;
	}
	if(n==1) cout<<m<<'\n';
	else if(n==2) cout<<m*(m-1)%mod<<'\n';
	else cout<<m*(m-1)%mod*qpow(m-2,n-2)%mod<<'\n';
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--) solve();
	return 0;
}
//code by A.Y.C.
```
:::

[AC 记录](https://www.luogu.com.cn/record/301189598)
