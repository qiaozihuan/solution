题目在[这里](https://www.luogu.com.cn/problem/P10455)。

~~我再不写题解我就要掉成绿名了，所以我就来写题解了。~~

## 解题思路

首先我们需要判断一个数字集合怎样才能符合标准，因为是随机选，并且 SPD 必须小于或等于 $k$，所以只要求出这个集合**最大的 SPD** 与 $k$ 比较即可。

But 最大的 SPD 怎么求？

根据直觉，最大的数与最小的数凑成一对，次大的数与次小的数凑成一对，以此类推下去，就能求出最大的 SPD。

但是直觉不一定每次都准，所以我们还是来证明一下吧。

给定 $a$,$b$,$c$,$d$ 四个数，且 $0 < a < b < c < d$。

根据直觉的话最大的 SPD 为 $(a - d)^2 + (b - c)^2$。

再来一个可能最大的 SPD：$(a - c)^2 + (b - d)^2$。

众所周知，可以通过两个数的差的正负来判断这两个数的大小。所以上面两式相减得：

$
\hspace{0.37cm} ((a - d)^2 + (b - c)^2) - ((a - c)^2 + (b - d)^2)\\
= (a - d)^2 + (b - c)^2 - (a - c)^2 - (b - d)^2\\
= a^2 - 2 \cdot a \cdot d + d^2 + b^2 - 2 \cdot c \cdot d + c^2 - (a^2 - 2 \cdot a \cdot c + c^2) - (b^2 - 2 \cdot b \cdot d + d^2)\\
= a^2 - 2 \cdot a \cdot d + d^2 + b^2 - 2 \cdot c \cdot d + c^2 - a^2 + 2 \cdot a \cdot c - c^2 - b^2 + 2 \cdot b \cdot d - d^2\\
= - 2 \cdot a \cdot d - 2 \cdot c \cdot d + 2 \cdot a \cdot c + 2 \cdot b \cdot d\\
= - 2 \cdot a \cdot d + 2 \cdot a \cdot c - 2 \cdot c \cdot d + 2 \cdot b \cdot d\\
= - 2 \cdot a \cdot (d + c) - 2 \cdot d \cdot (c + b)
$

最后的结果一看就是负数，所以我们的直觉是正确的！

再来想题目怎么做。我们可以从**当前这一段的开头**开始，向 $n$ 不断**扩展**，当我们扩展到第 $i$ 个数时，最大的 SPD **第一次超过了 $k$**，直接把第 $i$ 个数作为新的一段的开头即可，并累计答案。为啥这是对的？因为如果继续扩展的话最大的 SPD 是**不可能下降的**。为啥不可能下降？可以这样想：我们保持 $i$ 之前的数配对方式不变，$i$ 之后扩展的数不管怎么组合，SPD 都**只会是非负整数**，一个大于 $k$ 的数加一个非负整数一定是大于 $k$ 的。

但是似乎还有点问题：求最大的 SPD 需要**排序**！首先 $\mathrm{O}(n^2)$ 的暴力你们肯定都会，直接插入排序就行了，但是这样肯定过不了，我们必须对此做法进行**优化**。

一个一个的扩展太慢了，我们能不能一下扩展好几步呢？答案是能的，于是今天的主角来了！

**倍增**！

我们可以令 $l$ 为这一段的开头，$lt$ 为**将要扩展**的的第一个数的位置（即当前这一段**已确定的部分**末尾的下一个位置），$add$ 为扩展的步数，并且 $add$ 是**先增大、后减小**的，这样做时间复杂度会比较优秀。如果直接把 $[l,lt + add - 1]$ 这一段每次都直接排序的话，时间复杂度是 $\mathrm{O}(n \log^2 n)$ 的，过不去，需要进一步优化。由于 $[l,lt - 1]$ 这一段是已经确定了的，所以这一段的数的原本的位置就**不重要**了，直接用上次排好序的数组覆盖掉就行了，但是 $[lt,lt + add - 1]$ 这一段的数的原本的位置就很**重要**了（原因很简单，留给你们自己思考），我们得把这一段数复制一遍，然后排个序，再把 $[l,lt - 1]$ 与 $[lt,lt + add - 1]$ 合并（类似于归并排序的一次合并），也就是**二路归并**，得到一个排好序的 $[l,lt + add - 1]$ 这么一段。求出这一段的最大的 SPD 后，判断最大的 SPD 是否小于或等于 $k$，如果是，把排好序的这一段覆盖掉原序列的对应位置，方便下次合并时使用。这样做时间复杂度为 $\mathrm{O}(n \log n)$，可以过。

## 码儿

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;   //不开祖宗见 long long。
const int N=5e5+5;
int T,n,m,ans;
ll k;
ll a[N],b[N],c[N];
//以下是各个数组的作用：
//a：原数组，即题目中的 p。
//b：[lt,lt+add-1] 这一段排序时复制 a 用的。
//c：二路归并时的辅助数组。
inline ll read() {           //快读，没啥好看的。
	ll x=0,f=1;
	char c=getchar();
	while (!isdigit(c)) {f=(c=='-'?-1:1);c=getchar();}
	while (isdigit(c)) {x=(x<<3)+(x<<1)+(c^48);c=getchar();}
	return x;
}
ll sqr(ll x) {return x*x;}   //求 x^2 用的。
bool merge(int l,int r,int k) {
	for (int i=k;i<=r;i++) {b[i]=a[i];}    //把 [lt,lt+add-1] 这一段复制下来。
	sort(b+k,b+1+r);         //给 [lt,lt+add-1] 这一段排序。
	int i=l,j=k,cnt=0;       //二路归并。
	while (i<k && j<=r) {
		if (a[i]<=b[j]) {c[++cnt]=a[i++];}
		else {c[++cnt]=b[j++];}
	}
	while (i<k) {c[++cnt]=a[i++];}
	while (j<=r) {c[++cnt]=b[j++];}
	ll res=0;                //计算最大的 SPD。
	for (int i=1,j=cnt;i<j && i<=m;i++,j--) {
		res+=sqr(c[i]-c[j]);
	}
	if (res<=::k) {         //如果最大的 SPD 小于或等于 k。
		for (int i=1;i<=cnt;i++) {a[i+l-1]=c[i];}
		//把排好序的 [l,lt+add-1] 这一段覆盖掉原序列的对应位置的数，以备下次二路归并时使用。
		//[lt,lt+add-1] 已经确定加入这一段了，每个数原本的位置不重要了。
		return 1;            //可以扩展到 lt+add-1，返回 true。
	}
	return 0;      //不能扩展到 lt+add-1，返回 false。
}
int get(int l) {   //返回以 l 为开头的这一段的末尾的下一个位置。
	int lt=l,add=1;
	while (lt+add-1<=n && merge(l,lt+add-1,lt)) {lt+=add;add<<=1;}
	//add 先增大，如果 lt+add-1 大于 n 或 [l,lt+add-1] 这一段的最大 SPD 已超过 k，
	//就不可能再往后扩展了（至于原因自己想，前文对于后者有一定讲解）。
	while (add) {
	//add 开始减小，并且不会再增大，
	//因为每一个自然数都可以分解成若干个 2 的非负整数次幂的形式，且不重复。
		if (lt+add-1<=n && merge(l,lt+add-1,lt)) {lt+=add;}    //可以扩展就扩展。
		add>>=1;
	}
	return lt;
}
int main() {
	T=read();
	while (T--) {
		ans=0;     //ans 初始化。
		n=read();m=read();k=read();
		for (int i=1;i<=n;i++) {a[i]=read();}
		for (int i=1;i<=n;i=get(i)) {ans++;/*累计答案*/}   //i 相当于每一段的开头。
		printf("%d\n",ans);
	}
	return 0;
}
```

Thanks for reading！
