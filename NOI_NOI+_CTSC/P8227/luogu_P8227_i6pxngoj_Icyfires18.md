比赛时想出了正解但是码挂了，比赛后才 AC 掉的。

P.S.本篇可是当前最优解。update:(现在不是啦)

也可以参考一下 hzx2020 的[题解](https://www.luogu.com.cn/blog/hzx2020/solution-p8228)

### 简化题意

【[题链](https://www.luogu.com.cn/problem/P8227)】有两个括号序列，我们可以互相转换嵌套括号序列和平铺括号序列，对一个括号序列最少转换多少次能变成另一个括号序列？

### 正解思路

算法：贪心 + 较难递归；

时间复杂度：$O(n)$；

空间复杂度：$O(n)$；

注：

1. 现称一个合法括号序列为**一组括号**，一个平铺括号序列为**一排括号**，输入中的两个括号序列分别为**左序列**和**右序列**，“（）” 为**单位括号序列**，同层括号序列的最外侧括号为**子括号**；

2. 定义**铺平**指转换成平铺括号序列，**套起**指转换成嵌套括号序列。

#### Step 1

分析一下样例二转换的过程，我们能发现什么？

$$\rarr ((()())(()()))$$ 

$$\rarr ()()()()()()()$$

$$\rarr (()())(()())()$$

显然，左序列先是变成一排括号，再变成右序列的。

难不成答案就是先把左序列换成一排括号再换成右序列？

肯定不是的，如果本来就有相同的地方，那么为什么还需要再换呢。

所以意思就是只用换不相同的地方，那应该怎么判断不同呢？

首先可以看出，如果两组括号最外面一层的括号位置都不对应的话，转换必是要全部拆解成一排括号再来重组的。因为下一层的变换改变不了当前层序列的子括号位置，只有将全部还原成一排括号，才能重新确定最外层括号的位置，举个栗子。

$$\rarr (······)(··)(····)$$

$$\rarr ()()()()()()()()()$$

$$\rarr (····)(··)(······)$$

然后，只需找出所有的子括号位置不对应的最小括号序列，直接对其进行拆解铺平处理，统计答案就行了，就像下面一样。

$$\rarr (()(\textcolor{red}{(())()})\textcolor{red}{(())})(\textcolor{red}{()(())})$$ 

$$\rarr (()(\textcolor{red}{()()()})\textcolor{red}{()()})(\textcolor{red}{()()()})$$

$$\rarr (()(\textcolor{red}{(()())})\textcolor{red}{()()})(\textcolor{red}{(())()})$$

判断可以用双指针分别指向左右序列中同一层括号的位置，同时扫描序列即可。

**由此，先构造一个 Separate 函数，作用是分离出内容不同的最小括号序列，并传递其位置去处理。要注意的是，传递的两个序列的位置必须对应（即首末位位置相同）。**

#### Step 2

由上文可知，还要构造函数来计算传递的括号序列被拆解铺平所需的操作数。

至于将一排括号转换成另一个括号序列的操作数，其实和反过来铺平它的操作数是相同的。


定义当前括号序列为上一层括号中的完整序列，其子括号内则是完整下一层括号序列。

**令 $S_i$ 为第 $i$ 层当前括号序列，$F_i$ 为 $S_i$ 铺平的操作数，$D_i$ 为 $S_i$ 套起的操作数，$e$ 为单位括号序列。**

- 将当前括号序列铺平时，首先需要让下一层的括号序列全部都被套起，则对于每个子括号及以内，都可以用一次操作铺平（单位括号除外），随后当前序列被铺平。所述即为下式。

$$F_i=\sum{D_{i+1}+1},S_{i+1} \subset S_i$$

- 将当前括号序列套起时，若其子括号唯一（左右对应），则将下一层括号序列套起即可（单位括号除外）；若不唯一，还需先将当前括号序列铺平,再用一次操作套起。所述即为下式。

$$
D_i=\begin{cases}
0 &S_i=e \\
D_{i+1} &S_i=(S_{i+1}) \\
F_i+1 &S_i=(S_{i+1})_k
\end{cases}
$$

**由此，分别构造 turn0 和 turn1 函数互相递归，作用是计算铺平和套起当前括号序列的操作数，并返回计算结果。过程类似树形 DP ，但它是线性的。**

#### Step 3

先用 Predeal 函数预处理出配对括号的对应位置，再对 Separate 函数分离出的每对不同序列分别用 turn0 函数计算处理，将结果累加到答案上，完成即得总操作数。

### 代码解析

[AC 记录](https://www.luogu.com.cn/record/72042142)

1. Predeal 函数使用 stack 栈数据结构处理；

2. Separate 函数使用双指针扫描序列处理；

3. Separate 函数 while 循环解析：
	
    第一个 while ：若指向的子括号位置对应，则向下一层继续进行分离；
    
    第二个 while ：若位置不对应（第一个 while 跳出），则记现位置为起点，向后查找序列不对应的终点，铺平两点间序列，统计答案。
    
```
#include<iostream>
#include<cstdio>
#include<stack>
using namespace std;
const int N=1000001;
int n,ans;
int nxa[N],nxb[N];
char a[N],b[N];
void Predeal(char c[],int nx[]){
	stack<int>sta;
	register int i,k;
	for(i=1;i<=n;++i)
		if(c[i]=='(')sta.push(i);
		else nx[sta.top()]=i,sta.pop();
}
int turn0(char[],int[],int,int);
int turn1(char[],int[],int,int);
int turn0(char c[],int nx[],int l,int r){
	register int i,k=0;
	for(i=l;i<=r;i=nx[i]+1)
		if(i+1!=nx[i])k+=turn1(c,nx,i+1,nx[i]-1)+1;
	return k;
}
int turn1(char c[],int nx[],int l,int r){
	if(l+1==r)return 0;
	if(nx[l]==r)return turn1(c,nx,l+1,r-1);
	else return turn0(c,nx,l,r)+1;
}
void Separate(int l,int r){
	if(l>r)return;
	register int i=l,j=l,frn,bac;
	while(i<=r&&j<=r){
		while(i==j&&nxa[i]==nxb[j]&&i<=r){
			Separate(i+1,nxa[i]-1);
			i=nxa[i]+1,j=nxb[j]+1;
		}if(i>r)break;
		frn=i,i=nxa[i]+1;
		while(i!=j&&i<=r&&j<=r)
			if(i<=j)i=nxa[i]+1;
			else j=nxb[j]+1;
		if(i>r||j>r)bac=r;
		else bac=i-1;
		ans+=turn0(a,nxa,frn,bac);
		ans+=turn0(b,nxb,frn,bac);
	}
}
int main(){
	scanf("%d\n",&n);
	scanf("%s%s",a+1,b+1);
	Predeal(a,nxa);
	Predeal(b,nxb);
	Separate(1,n);
	printf("%d",ans);
	return 0;
}
```

**Thx for reading:)**

谢谢审核求过，这篇原来就是审过了的qwq
