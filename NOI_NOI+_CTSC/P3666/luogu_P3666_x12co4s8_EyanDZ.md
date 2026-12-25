# P3666 [USACO17OPEN] COWBASIC P 题解

## 前言

模拟赛考到了这个题目，比赛时候最后 $20$ 分钟想到了做法。

本文旨在解决算法流程和一些细节问题。

## 主要算法

首先，如何解决**循环嵌套**计算一些变量的值？

这个循环嵌套可能有**非常非常多**次，直接一个个暴力计算会非常慢。

暴力计算依据的是什么呢？我们需要**在内存之中**取其它变量的值，才能算出这个变量的答案。

暴力计算启发我们考虑赋值语句中**变量相互之间的关系**。

比如，考虑下面的语句：`a=a+b+b+a+c+1+1+1`（括号已经去掉）。

我们想想能不能**写成一个矩阵**的形式转移。即经过了这次操作之后，别的其它变量不变，而这个变量改变。

幸运的是，矩阵乘法就是符合这样条件的操作。

具体而言，假设我们原来内存中的变量有 $n$ 个，那么我设置一个 $(n+1)$ 维向量 $\vec A$，第一位存常数 $1$ 的系数，剩下 $n$ 位为各个变量的系数。那么复制操作就相当于对 $\vec A$ **乘上**（注意乘法顺序）一个指定的矩阵 $B$。

举例：对于上面那个 `a=a+b+b+a+c+1+1+1` 的语句而言，假设原来的向量为 

$$\vec A=\begin{bmatrix}1\\9\\1\\9\end{bmatrix}$$

，那么这条赋值语句**所对应的转移矩阵**就是 

$$B=\begin{bmatrix}1&0&0&0\\3&2&2&1\\0&0&1&0\\0&0&0&1\end{bmatrix}$$

，我们的转移就是 

$$B\times \vec A=\begin{bmatrix}1&0&0&0\\3&2&2&1\\0&0&1&0\\0&0&0&1\end{bmatrix}\times \begin{bmatrix}1\\9\\1\\9\end{bmatrix}$$

。注意在实际乘法的时候 $\vec A$ 在 $B$ 的右边。

于是赋值操作就转化成了这样一个东西：最初是一个对角矩阵，但是在**被赋值量**那一行比较特殊，转化成为了**和各个内存已知量的系数**。

值得注意的是，一个向量 $\vec A$ 两个赋值操作 $B1,B2$ 之后，这个向量应该是 $B2\times B1\times \vec A$。这里读起来很困惑，但是在具体程序编写的时候只需要注意：新变量在**乘号左边**，旧变量**在乘号右边**就可以解决问题了。

实际上我们甚至**不需要**维护向量，只需要维护这些**转移矩阵**的乘积就好了。

分析以下时间复杂度：$O(n^3\times 50\times \log 10^5)$，$n$ 为变量个数，实际上时间复杂度远不到 $9\times 10^8$ 这个规模。

所以应该可以通过。实际上飞快。

## 程序流程

在一切的之前，先**输入**。具体而言，使用一个字符**指针** `s` 读入所有**字符串**。

```cpp
char*s=new char[51419];
fread(s,1,51419,stdin);
```

然后我们就可以通过 `*s` 来访问当前的单字符了。用 `++s` 来访问下一个字符。

这样的读法可以**解决换行或是空格无法读入**的问题，使用 `fread` 可以直接读到 EOF 符号。

---

首先明确一个事实：我们的程序体本身就是需要**返回一个矩阵**的。

然后一个程序体的答案**初始**是**单位矩阵**，即对角线为 $1$。

当有**赋值操作**时候，乘上那个赋值矩阵；

当里面有**循环操作**的时候，递归进去，乘上这个递归所得答案矩阵的多少次方，即为答案。

当里面有 `RETURN` 指令的时候，直接输出答案。

当里面有 `}` 的时候，直接返回答案。

这里有一些实现技巧。

首先先把矩阵封装成为一个类，这不需要细讲。

其次，观察所有字符、指令都是由空格分隔开来的，所以我们可以编写这样一个 `Token()` 指令：

```cpp
string Token(){string ss;
	for(;*s<33;++s);//过滤前面空格/换行符
	for(;*s>32;ss+=*s++);//把非空格/换行符的字符一个个加进 ss 里面
	return ss;}
```

这样就可以得到一个过滤了空格的字符串了。

这里还需要编写一个函数 `Type`，判断一个字符串 `st` 的类型是什么。

```cpp
I Type(cs string&st){
	if(isdigit(st[0]))return 0;//表示是循环前的数字
	if(islower(st[0])){//表示是小写字母，这就是 assign 操作
		if(!m.count(st))m[st]=++n;//这里存入新的一个字符串
		return 1;}//表示这是一个字符串
	if(st[0]=='}')return 3;//表示终止标志
	if(st[0]=='R')return 2;//表示输出答案。
	return -1;}
```

那么，我们在这个循环体内部，不断得到 `Token`，对于类型判断一下，主循环部分就写完了。

```cpp
Ma FOR(){
	Ma re(1);
	for(string token;;){
		switch(Type(token=Token())){
		case 0:re=(FOR()^(stoi(token)))*re;break;//这是一个数字，证明有一个新的循环，应该递归下去。
                //这里就是内部递归下去的矩阵的 stoi(token) 次方，其中这个 stoi 指令代表字符串转成的 int 类型整数
		case 1:re=Expr(m[token])*re;break;//这是一个赋值操作，赋值操作应该递归下去。
                //Expr 是表达式函数，等会讲
		case 2:printf("%d",re.a[m[token=Token()]][0]);//这是 RETURN 操作，直接输出答案。
		case 3:return re;}}}//这是右括号，直接返回答案
//注：这里的矩阵乘法是右乘，即如果有一个新答案 new，那么 re=new*re。
```

然后，讨论 `Expr` 函数。它也需要返回一个矩阵。

考虑到只需要把这行全部读完就行了，然后判断读入的 `Type`，如果是小写字母或者数字就加上这个 `token` 的贡献。

```cpp
Ma Expr(I p){
	Ma re(1);re.a[p][p]=0;
	for(string token;;){
		switch(Type(token=Token())){//获取新的 token
		case 0:re.a[p][0]+=stoi(token);break;//获取数字
		case 1:re.a[p][m[token]]+=1;}//获取字母所对应的编号
		for(;*s<33&&*s!='\n';++s);//这里是一直读到换行
		if(*s=='\n'){return re;}}//如果换行就直接返回并且退出
}
```

于是这题的主要过程就结束啦！

汇总一下，总代码是这样的：

```cpp
#include<bits/stdc++.h>
#define fd(i,a,b) for(I i=(a);i>=(b);--i)
#define cs const 
#define O operator
using namespace std;typedef int I;
const I N=105,mod=1e9+7;
char*s=new char[51419];
I n;
struct Ma{I a[N][N];
	Ma(I t){memset(a,0,sizeof(a));fd(i,n,0)a[i][i]=t;}
	Ma O*(cs Ma b){Ma c(0);
		fd(i,n,0)fd(k,n,0)if(a[i][k])fd(j,n,0)c.a[i][j]+=1ll*a[i][k]*b.a[k][j]%mod,c.a[i][j]%=mod;
		return c;}
	Ma O ^(I k){Ma a(1),x(1);x=*this;
		for(;k;k>>=1,x=x*x)if(k&1)a=a*x;
		return a;}};
map<string,I>m;
string Token(){string ss;
	for(;*s<33;++s);
	for(;*s>32;ss+=*s++);
	return ss;}
I Type(cs string&st){
	if(isdigit(st[0]))return 0;
	if(islower(st[0])){
		if(!m.count(st))m[st]=++n;
		return 1;}
	if(st[0]=='}')return 3;
	if(st[0]=='R')return 2;
	return -1;}
Ma Expr(I p){
	Ma re(1);re.a[p][p]=0;
	for(string token;;){
		switch(Type(token=Token())){
		case 0:re.a[p][0]+=stoi(token);break;
		case 1:re.a[p][m[token]]+=1;}
		for(;*s<33&&*s!='\n';++s);
		if(*s=='\n'){return re;}}
}Ma FOR(){
	Ma re(1);
	for(string token;;){
		switch(Type(token=Token())){
		case 0:re=(FOR()^(stoi(token)))*re;break;
		case 1:re=Expr(m[token])*re;break;
		case 2:printf("%d",re.a[m[token=Token()]][0]);
		case 3:return re;}}}
I main(){
	fread(s,1,51419,stdin);FOR();
	return 0;
}
```
