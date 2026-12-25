首先考虑暴力。

根据 oi-wiki，做一遍 IFWT，不需要除以二即可得到原来的集合每个数乘上 $2^n$。

进一步的，就是 FWT。

发现有 $26\sim32$ 分不等，考虑子任务一。

我当时是随便构造高维前后缀和，转化成了高维前缀和形式，然后发现就会做了，但是这并没有用，因为直接做就行。

考虑我们先在最高位上跑一轮合并。

这时候两边没有关联，我们希望取到右边，右边还原后不是全零当且仅当此时不全零，反证法容易证明，具体的，假设原来全零，现在一定全零。现在全零，还原后一定全零。

然后我们就知道递归哪边了，次数就是 $2n$ 级别，有五十多分。

考虑子任务二。

类似递归，但是不再能简单分辨在哪边了。

我们分类讨论。

如果 $p$ 在左边，那么肯定去左边递归。

$p$ 在整个区间右边那就和子任务一一样了。

难点在于 $p$ 在右边。

那就都试试呗。

先考虑左边，然后递归右边。

这不就是线段树么？

这样的话每个去左边的大小都不一样，于是类似发现就是 $4n$ 的了，符合要求。

```cpp
#ifndef POWERBREAK_H
#define POWERBREAK_H

class S {
 private:
  void* ptr;  // 指向T的指针，但选手不知道T的具体类型
 public:
  S();                               // 默认构造函数
  S(const S& other);                 // 拷贝构造函数
  S(S&& other) noexcept;             // 移动构造函数
  S& operator=(const S& other);      // 拷贝赋值运算符
  S& operator=(S&& other) noexcept;  // 移动赋值运算符
  ~S();                              // 析构函数
  friend S operator+(const S& x, const S& y);
  friend S operator-(const S& x);
  friend bool operator==(const S& x, const S& y);
};

extern const S emptyinfo;

bool isempty(const S& x);

S solve(int n, S* f, int p);

#endif
#include<bits/stdc++.h>
using namespace std;
void merge(S &a,S &b){
	S u,v;
	u=a,v=b;
	a=u+v,v=-v,b=u+v;
}
S solve(int n, S *f, int p) {
	int z;
	z=0;
	for(int i=n-1;i>=0;i--){
		for(int j=0;j<(1ll<<i);j++){
			merge(f[z+j],f[z+j+(1ll<<i)]);
		}
		if(p>=z+(1ll<<i)){
			z+=(1ll<<i);
		}
	}
	if(!isempty(f[p])){
		return f[p];
	}
	while(z){
		int g;
		g=(z&(-z));
		z-=g;
		bool fl;
		fl=0;
		for(int i=z;i<z+g;i++){
			if(!isempty(f[i])){
				fl=1;
			}
		}
		if(!fl){
			continue;
		}
		for(int i=0;i<g;i++){
			f[i]=f[i+z];
		}
		n=__lg(g);
		break;
	}
	z=0;
	for(int i=n-1;i>=0;i--){
		bool fl;
		fl=0;
		for(int j=0;j<(1ll<<i);j++){
			if(!(f[z+j]==f[z+j+(1ll<<i)])){
				fl=1;
			}
			merge(f[z+j],f[z+j+(1ll<<i)]);
		}
		if(fl){
			z+=(1ll<<i);
		}
	}
	return f[z];
}
```
