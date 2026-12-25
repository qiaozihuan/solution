场外口胡，假了轻点骂/ll。

全世界都能去 APIO 而我不变。

感觉放 CF 也就是个 div1C/D 左右的题，*2500 左右吧。

## Sub2

秒了的。

构造 $\{4,6\}$。那么有问题的蛋糕绝对是第一个。

查询 $\{0,1\}$ 和 $\{2\}$，那么：

- $1+4<6$。
- $2+4=6$。
- $3+4>6$。

## Sub3

10min 会的。

$2^{30}>10^9$，考虑二进制拆掉。

构造 $2^0,2^1\cdots 2^{29}$。如果查询 $[0,x-1]$ 和 $\{x\}$，那么 $\sum_{i=0}^{x-1} 2^i=2^x-1$，所以如果不是大于那么就有问题。

于是就倒着枚举 $x$。

如何求出大小是简单的，因为已经知道了有问题的蛋糕的下标 $pos$，所以每次尝试删除一个 $2^i$ 就行了。

记得判答案是 $1$ 的 corner。

询问次数刚好 $30$ 次。

## Sub4

50min 左右会的。（Fun Fact：我一开始在想沿袭我 sub2 的做法，把一个数表示成 $\sum k_ib_i$ 的形式卡了好久）。

$3^7=2187$，$2000<2187<2000+200$，每次要排除 $\frac 23$。

你这也太困难了吧！如何在一次询问中让每种结果都能区分其他 $\frac 23$。

考虑一个朴素的构造，构造 $1,2,3,\cdots,3^7$。

每次我们将序列按下标分成 $6$ 段，然后询问：

- 第一段和第六段。
- 第二段和第五段。

那么我们就能区分掉了，大概就是返回 $-1$ 在第一二段，返回 $0$ 在第三四段，返回 $1$ 在第五六段。

```cpp
#include<bits/stdc++.h>
using namespace std;

int compare_tastiness(std::vector<int> S1, std::vector<int> S2);

std::vector<int> bake_cakes(int n, int w, int k){
	if(w==1e9){
		vector<int> v;
		for(int i=0;i<30;i++) v.push_back(1<<i);
		return v;
	}
	if(w==3) return {4,6};
	if(w==100){
		vector<int> v;
		for(int i=1;i<=243;i++) v.push_back(i);
		return v;
	}
	vector<int> v;
	for(int i=1;i<=2187;i++) v.push_back(i);
	return v;
}
int find_tastiness(int m, int w, int k){
	if(w==1e9){
		for(int i=29;i>=1;i--){
			vector<int> v1,v2;
			v2.push_back(i);
			for(int j=0;j<i;j++) v1.push_back(j);
			int qwq=compare_tastiness(v1,v2);
			if(qwq==-1){
				vector<int> v3;
				v3.push_back(i);
				v2.clear();
				v2.push_back(i+1);
				int res=(1<<i);
				for(int j=i-1;j>=0;j--){
					v1.clear();
					for(int k=0;k<j;k++) v1.push_back(k);
					for(int k:v3) v1.push_back(k);
					if(compare_tastiness(v1,v2)==-1){
						v3.push_back(j);
						res+=(1<<j);
					}
				}
				return res;
			}
		}
		return 1;
	}
	if(w==3){
		int qwq=compare_tastiness({0,1},{2});
		if(qwq==-1) return 1;
		if(qwq==0) return 2;
		return 3;
	}
	int l=1,r=m;
	while(l+2<r){
		int len=(r-l+1)/3;
		int md1=l+len;
		int md2=r-len;
		int mlen=(len+1)/2;
		vector<int> v1,v2;
		for(int i=1;i<=mlen;i++){
			v1.push_back(l+i-2);
			v1.push_back(r-i+1);
			v2.push_back(l+i-2+mlen);
			v2.push_back(r-i+1-mlen);
		}
		int qwq=compare_tastiness(v1,v2);
		if(qwq==1) r=md1-1;
		if(qwq==-1) l=md2+1;
		if(!qwq) l=md1,r=md2;
	}
	int qwq=compare_tastiness({l-1,r},{l,r-1});
	if(qwq==1) return l;
	if(qwq==-1) return r;
	return l+1;
}
```
