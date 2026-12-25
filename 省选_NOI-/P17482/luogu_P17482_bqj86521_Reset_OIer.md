# P17482 题解

**前情提要**：既然是 CSP 初赛的题目，那不得来一篇比赛代码的题解呀。

## 思路

每名学生有两个方向：希望标准答案**靠近自己**（$s_i=1$）还是**远离自己**（$s_i=-1$）。

枚举所有 $2^n$ 种 $s$，对于每道题 $j$，统计方向加权和：

$q_j = \sum_{i=1}^{n} s_i \cdot v_{ij}$。

其中 $v_{ij}=1$ 表示第 $i$ 名学生第 $j$ 题选 `A`，$v_{ij}=-1$ 表示选 `B`。

对固定的 $s$，每道题独立选更有利的答案，总贡献为：

$C + \sum_{j=1}^{m} \lvert q_j \rvert$。

其中 $C=-\sum_{i=1}^{n}(m-2x_i)$。

用**格雷码**枚举，相邻状态只差一位，可以 $O(m)$ 增量更新。

最后根据最优 $s$ 构造答案：每道题算 $v=\sum s_i v_{ij}$，$v\ge(n\bmod 2)$ 填 `A`，否则填 `B`。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int x[200005],c[200005];
string a[200005];
int s[200005];
int q[200005];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin>>n>>m;
	for(int i=0;i<n;i++){
		cin>>x[i];
		c[i]=m-2*x[i];
	}
	for(int i=0;i<n;i++){
		cin>>a[i];
	}
	for(int i=0;i<n;i++){
		s[i]=-1;
	}
	for(int j=0;j<m;j++){
		q[j]=0;
	}
	int C=0,S=0;
	for(int i=0;i<n;i++){
		C-=c[i];
		for(int j=0;j<m;j++){
			if(a[i][j]=='A'){
				q[j]--;
			}
			else{
				q[j]++;
			}
		}
	}
	for(int j=0;j<m;j++){
		S+=llabs(q[j]);
	}
	int ans=C+S;
	unsigned long long best=0,lst=0;
	for(unsigned long long mask=1;mask<(1ULL<<n);mask++){
		unsigned long long g=mask^(mask>>1);
		unsigned long long d=g^lst;
		int k=__builtin_ctzll(d);
		C-=2ll*s[k]*c[k];
		for(int j=0;j<m;j++){
			int old=q[j];
			int v;
			if(a[k][j]=='A'){
				v=1;
			}
			else{
				v=-1;
			}
			q[j]-=2ll*s[k]*v;
			S+=llabs(q[j])-llabs(old);
		}
		s[k]=-s[k];
		if(C+S>ans){
			ans=C+S;
			best=g;
		}
		lst=g;
	}
	for(int i=0;i<n;i++){
		if((best>>i)&1){
			s[i]=1;
		}
		else{
			s[i]=-1;
		}
	}
	string res(m,'A');
	for(int j=0;j<m;j++){
		int v=0;
		for(int i=0;i<n;i++){
			if(a[i][j]=='A'){
				v+=s[i];
			}
			else{
				v-=s[i];
			}
		}
		if(v>=(n&1)){
			res[j]='A';
		}
		else{
			res[j]='B';
		}
	}
	cout<<res<<'\n';
	return 0;
}
```

## 复杂度

- 时间：$O(2^n \cdot m)$。
- 空间：$O(n+m)$。
