# 思路
Lyndon 分解可以将一个字符串分为若干个 Lindon 串，并且前一个 Lindon 串的字典序大于等于后一个 Lyndon 串的字典序。

用三个指针维护：$i,k,j,l$ 分别维护新的 Lyndon 串的起始位置，当前枚举到的位置，维护从 $i$ 开始的字符串到 $k$ 的最短的 Lyndon 循环，那么如果  $s_k=s_j$ 的话，$j+1,k+1$ 维护循环长度。

例如：abcabc

$k$ 在 $3$ 的时候，$j=0$，$k$ 在 $4$ 的时候 $j=1$，$k$ 在 $5$ 的时候 $j=2$。

1. 那么如果 $s_k=s_j$ 的话，$j+1,k+1$ 维护循环长度。

2. $s_j<s_k$ 的话，表示从 $i$ 开始变成了一个新的 Lyndon 串。

例如：abcabd

$k=3$ 时，$j=0$，$k=4$ 时，$j=1$，$k=5$ 时，$j=0$。

因为 Lyndon 分解是要保证前一个 Lyndon 串的字典序大于等于后一个串的字典序，所以 abd 把 abc 合并了。

3. $s_j>s_k$，也就说明后面的循环的 Lyndon 串要小于前面的了，于是循环结束，以后面的循环开始下一个 Lyndon 分解。

例如：abcabb

$k=5$ 时，$j=3$，发现 $s_k$ 比较小，于是爆炸，然后 $i$ 从 $3$ 开始，$j$ 从 $3$ 开始，$k$ 从 $4$ 开始重新 Lyndon 分解。

可证 Lyndon 分解的时间复杂度是 $O(n)$ 的。

# 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
char s[10000007];
vector<int> g;
int ans;
void lyndon(char *s){
	int n=strlen(s);
	for(int i=0;i<n;){
		int j=i,k=i+1;
		while(k<n&&s[j]<=s[k]){
			if(s[j]==s[k]) j++;
			else j=i;
			k++;
		}
		while(i<=j){
			i+=k-j;
			ans^=i;
			g.push_back(i-1);
		}
	}
}
int main(){
	cin>>s;
	lyndon(s);
	cout<<ans;
}
```
