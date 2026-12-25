[题目传送门](https://www.luogu.com.cn/problem/P2561)

---

## 题目解析
很显然的一道 [Pólya 定理](https://www.luogu.com.cn/problem/P4980) 模板题。

### Pólya 定理

对于一个由 $G$ 个置换构成的置换群，用 $k$ 种颜色染色的本质不同方案数为：

$$
\frac{1}{|G|} \sum_{g\in G} k^{c(g)}
$$

其中：

- $|G|$ 为置换群的大小；
- $c(g)$ 是置换 $g$ 的循环节个数；
- 本题中 $k=2$（只有黑白两种颜色）。

证明见 [OI-Wiki](https://oi-wiki.org/math/combinatorics/polya/)。

### 置换群分析

我们令瓷砖数量 $m=\frac{n(n+1)}{2}$。

1. 恒等变换

每一块瓷砖都和自己构成一个循环。循环节个数为 $m$。

2. 旋转变换

共有两种旋转，分别为顺时针旋转 $120\degree$ 和旋转 $240\degree$。

当旋转 $3$ 次后，回到本身，因此有 $\frac{m}{3}$ 个循环节。

然而在 $n=3k+1(k\in N)$ 的时候，中间会有单独的 $1$ 个瓷砖构成一个循环节，因此循环节数量为 $\lfloor\frac{m}{3}\rfloor+1$。

将上述两种情况合并，得到答案为 $\lceil\frac{m}{3}\rceil$。

3. 对称变换

对于正三角形的三条对称轴都有一次对称变换，共有三种。

在对称轴上有 $\lceil\frac{n}{2}\rceil$ 个瓷砖，各成一个循环节；另外的瓷砖两两对应一个循环节。因此共有 $\frac{m-\lceil\frac{n}{2}\rceil}{2}+\lceil\frac{n}{2}\rceil=\frac{m+\lceil\frac{n}{2}\rceil}{2}$。

### 综上所述

$$
ans=\frac{1}{6}(2^m+2\times2^{\lceil\frac{m}{3}\rceil}+3\times2^{\frac{m+\lceil\frac{n}{2}\rceil}{2}})
$$

需要使用高精度。

## 代码
:::success[[AC 记录](https://www.luogu.com.cn/record/264262966)]
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	string num;
	void add(string x){ // 高精加高精
		string ans;
		int jw=0; // 进位
		int i=num.length()-1,j=x.length()-1;
		while(i>=0||j>=0||jw>0){
			if(i>=0) jw+=num[i--]-'0';
			if(j>=0) jw+=x[j--]-'0';
			ans=(char)(jw%10+'0')+ans;
			jw/=10;
		}
		num=ans;
	}
	void mul(int x){ // 高精乘低精
		int jw=0; // 进位
		for(int i=num.length()-1;i>=0;i--){
			jw+=(num[i]-'0')*x;
			num[i]=jw%10+'0';
			jw/=10;
		}
		while(jw>0){
			num=(char)(jw%10+'0')+num;
			jw/=10;
		}
	}
	void div(int x){ // 高精除以低精
		string ans;
		int ys=0; // 余数
		for(int i=0;i<num.length();i++){
			ys=ys*10+num[i]-'0';
			ans+=(ys/x)+'0';
			ys%=x;
		}
		// 去前导零
		int pos=0;
		while(pos<ans.length()-1&&ans[pos]=='0') pos++;
		num=ans.substr(pos);
	}
} a,hh,yy,ww;
int n,h,y,w;
signed main(){
	cin>>n;
	a.num="0",hh.num="1",yy.num="1",ww.num="1";
	h=n*(n+1)/2;
	y=(h+2)/3; // 等价于 ceil(h/3.0)
	w=(h+(n+1)/2)/2; // (n+1)/2 等价于 ceil(n/2.0) 
	for(int i=1;i<=h;i++) hh.mul(2);
	for(int i=1;i<=y;i++) yy.mul(2);
	yy.mul(2);
	for(int i=1;i<=w;i++) ww.mul(2);
	ww.mul(3);
	a.add(hh.num),a.add(yy.num),a.add(ww.num),a.div(6);
	cout<<a.num;
	return 0;
}
```
:::

## 后记
:::info[后记]
~~本题最大难点是推公式的时候和[同学](https://www.luogu.com.cn/user/1293987)抢纸。~~
:::
