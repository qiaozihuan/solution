[题目传送门](https://www.luogu.com.cn/problem/P6114)

本题解讲解的方法是 Duval 算法。
### Duval 算法
Duval 是一种可以在 $O(n)$ 的时间复杂度完成字符串的 Lyndon 分解。对于任意的一个字符串 $s$ 可以分成 $a,b,c$ 三个部分:
- $a$ 在最前面，且 $a$ 为 Lyndon 串。
- $b$ 在中间，并且由多个循环节构成，每一个循环节都是 Lyndon 串，后面多余一部分为循环节的前缀。
- $c$ 为未处理部分。

所以我们只需要用 $i$ 进行遍历，$i$ 代表 $b$ 首字母的下标，每一次循环用 $j$ 代表向 $b$ 后插入的 $c$ 首字母的下标，$k$ 代表 $b$ 的上一个循环节的对应字符，所以会有一下三种情况：
-  $s[j]=s[k]$ 这代表将 $s[j]$ 加入进去若后面字符继续相同将成为又一个循环节，故 $j,k$ 自增即可。
- $s[j]>s[k]$ 之前的循环被破坏，但它还是一个 Lyndon 串，所以 $j$ 自增，$k=i$。
- $s[j]<s[k]$ 时前面的都不成立，所以不自增，而是跳出循环记录分解，每一次都是一个一个循环节地增加 $i$，然而此时一个循环节的长度正好是 $j-k$。

### Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const long long N=5*1e6+1;
int cnt;
char s[N];
int main(){
		scanf("%s",s+1);
		for(int i=1;i<=strlen(s+1);){
			int j=0,k=0;
			for(j=i+1,k=i;j<=strlen(s+1)&&s[k]<=s[j];){
				if(s[j]==s[k]){
					k++;
				} else{
				k=i;
				}j++;
			}
			while(i<=k){
				cnt^=i+j-k-1;
				i+=j-k;
			}
		}
		cout<<cnt;
		return 0;
} 
```
注：本题解代码需要 O2 优化，因字符串过长所以不用字符串类型。
