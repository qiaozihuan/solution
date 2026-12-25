用尽量少的变量实现判断两种类型的括号序列是否合法。

考虑如下流程：

1. 从左往右扫描括号，假设扫描到第 $i$ 个括号，找到和它匹配的括号 $j$。
2. 从 $j$ 扫描回 $i$，要求 $i$ 和 $j$ 之间不同于 $i$ 的括号类型的括号是匹配的。

判断括号是否匹配和找匹配某个括号的括号，可以用栈维护，记录栈中还有多少个括号没有被匹配。设为 $s$。

需要记录 $i,j,s$，以及当前处理到的括号类型和当前是第一步还是第二步。

传递的数最大为 $4n^3<2^{22}$，可以通过。

:::info[代码]
```cpp
#include"Memory_lib.h"
using namespace std;
int Memory(int N,int M) {
	if(M>=4000000) return -1;
	int i,j,s,tp,pro; char gt;
	i=M%100+1,j=M/100%100+1,s=M/10000%100;
	tp=M/1000000%2,pro=M/2000000%2;
	if(i<=0||i>N||j<=0||j>N) return -2;
	if(i==j) {
		gt=Get(i);
		tp=gt=='['||gt==']';
		pro=0,s=1;
		if(gt=='<'||gt=='[') ++j;
		else --j;
	} else if(pro==0) {
		gt=Get(j);
		if(tp==(gt=='['||gt==']')) {
			if(i<j) {
				if(gt=='<'||gt=='[') ++s;
				else --s;
			} else {
				if(gt=='>'||gt==']') ++s;
				else --s;
			}
		}
		if(s==0) {
			pro=1,tp^=1,s=0;
		} else if(s<0) return -2;
		else {
			if(i<j) ++j;
			else --j;
		}
	} else if(pro==1) {
		gt=Get(j);
		if(tp==(gt=='['||gt==']')) {
			if(i<j) {
				if(gt=='>'||gt==']') ++s;
				else --s;
			} else {
				if(gt=='<'||gt=='[') ++s;
				else --s;
			}
		}
		if(s<0) return -2;
		else if(i-j==1||j-i==1) {
			if(s!=0) return -2;
			else if(i==N) return -1;
			else ++i,j=i,tp=pro=0;
		} else {
			if(i<j) --j;
			else ++j;
		}
	}
	if(j<=0||j>N) return -2;
	return (i-1)+(j-1)*100+s*10000+tp*1000000+pro*2000000;
}
```
:::
