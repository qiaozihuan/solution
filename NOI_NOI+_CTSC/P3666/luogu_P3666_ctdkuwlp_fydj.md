# 题解

### 题目大意

给你一段 CowBasic 语言的代码，要求输出返回的值。

---

### 算法

这一道题目的一大难点就是如何优化大量的循环。如果只有一个变量的话，可以构造公式，然而这对于多个变量的情况来说并不适用。

注意到每一个循环其实就是把一堆变量反复多次相互进行复杂的操作。那么思考一下就会想到用**矩阵**来处理。

具体来说，假设只有 $a$，$b$，$c$ 三个变量，那么可以构造出这样一个矩阵：

$$
Ans = \left [ {\begin{array}{cc}1 & a & b & c \\\end{array} } \right ]
$$

如果有一个赋值结构：$a=a+b+c+5$，那么可以构造出这样一个矩阵：

$$
opt = \left [ { \begin{array} {cc} 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & \\ 1 & 0 & 1 & 0 & \\ 5 & 0 & 0 & 1 \\\end{array} } \right ]
$$

把它们相乘就得到进行完一次操作以后的矩阵了。

想清楚了这个，接下来的操作也就变得简单了。我们可以把每一个赋值结构看成一个矩阵，同一个循环里的多个赋值结构可以通过简单的矩阵乘法来把它们合并成一个矩阵，一个循环也可以在它里面的操作全部合并成一个矩阵了以后使用矩阵快速幂来化成一个矩阵，最后只要把剩下的几个矩阵和 $Ans$ 矩阵乘起来就得到答案了。

---

### 输入

输入不算一个难点，但是比较麻烦。观察到变量与变量之间、表达式与括号之间、符号与符号之间都有空格分开，这使得我们可以直接用 cin 读入 string 完成输入。

一边输入的时候还要一边判断，如果输入的是一个数字，那么就意味着有一个新的 $Moo$ 循环，读入两个没有用的标志符以后开始递归处理这一个循环。如果读到的是一个英文，这意味着正在读入一个赋值结构，然后递归读入后面的表达式就好了。如果读入的赋值结构的左值没有出现过，那么就把 $Ans$ 矩阵的宽度加一，再把 $opt$ 矩阵的高度和宽度都加一。

---

### 细节

打完代码以后在 jzoj 上交了一次，发现 RE 了。这说明有一些细节没有实现到位。

1. 一个矩阵要用二维 vector 进行存储，原因是在用到递归的时候，返回的矩阵大小太大，导致栈空间不够。

2. 矩阵快速幂不要用递归做，原因同上。

当然，栈空间不够的问题也可以用手动模拟栈的方式来解决。

---

### 代码

最后附上又臭又长的代码：

```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<vector>
#include<cstdio>
#include<cmath>
#include<unordered_map>
#define N 102
#define rei 
#define isnum(check_num) ((check_num)>47&&(check_num)<58)
#define Add(be_adder,adder) be_adder=(be_adder+(adder))%moder
using namespace std;
typedef long long ll;
char chart; bool fushu;
template <typename T> void read(T &a) { a=fushu=0; do chart=getchar(); while((chart<48||chart>57)&&chart!='-'); if(chart=='-') fushu=1,chart=getchar(); do a=(a<<1)+(a<<3)+(chart^48),chart=getchar(); while(chart>47&&chart<58); if(fushu) a=-a; return ; }
template <typename T,typename ...Args> void read(T &a,Args &...args) { read(a); read(args...); return ; }
const ll moder=1000000007;
string str;
unordered_map <string,int> Names={}; int sz=1;
ll kuai(ll a,ll b) { if(b==1) return a; ll t=kuai(a,b>>1); if(b&1) return t*t%moder*a%moder; else return t*t%moder; }
struct ju { int height,weight; vector<vector<ll>> a;
	void setju(int ht,int wt) { rei int i; height=ht,weight=wt; vector<ll> hang={}; for(i=0;i<=wt;++i) hang.push_back(0); for(i=0;i<=ht;++i) a.push_back(hang); return ; }
	void addlie() { rei int i; ++weight; for(i=0;i<=height;++i) a[i].push_back(0); return ; }
	void addhang() { rei int i; ++height; vector<ll> hang={}; for(i=0;i<=weight;++i) hang.push_back(0); a.push_back(hang); return ; }
	void print() { rei int i,j; printf("%d*%d\n",height,weight); for(i=1;i<=height;++i) { for(j=1;j<=weight;++j) printf("%lld ",a[i][j]); printf("\n"); } printf("\n"); return ; }
	friend ju operator * (const ju a,const ju b) {
		rei int i,j,k; ju ans={};
		ans.setju(a.height,b.weight);
		for(i=1;i<=ans.height;++i)
			for(j=1;j<=ans.weight;++j)
				for(k=1;k<=a.weight;++k)
					ans.a[i][j]=(ans.a[i][j]+(ll)a.a[i][k]*b.a[k][j]%moder)%moder;
		return ans;
	} 
} ans={},opt={};
int ka[N]={},ska;
ju kuai(ju a,int b) {
	ju rey=a;
	ska=0; while(b) ka[++ska]=b&1,b>>=1; --ska;
	while(ska) { rey=rey*rey; if(ka[ska]) rey=rey*a; --ska; }
	return rey;
}
struct line { int sz; vector<ll> a={};
	void print() { rei int i; for(i=1;i<=sz;++i) printf("%lld ",a[i]); printf("\n"); return ; }
	void setline(int lg) { rei int i; sz=lg; for(i=0;i<=sz;++i) a.push_back(0); return ; }
	friend line operator + (const line a,const line b) {
		rei int i; line ans={};
		ans.setline(a.sz);
		for(i=1;i<=ans.sz;++i) ans.a[i]=(a.a[i]+b.a[i])%moder;
		return ans;
	}
};
ll change(string str) { ll rey=0; rei int i,len; for(i=0,len=str.length();i<len;++i) if(isnum(str[i])) rey=(rey<<1)+(rey<<3)+(str[i]^48); else break; return rey; }
line shi() {
	line rey={};
	cin>>str; rey.setline(sz);
	if(isnum(str[0])) rey.a[1]=change(str);
	else if(str[0]=='(') rey=shi(),cin>>str>>str>>str,rey=rey+shi(),cin>>str;
	else rey.a[Names[str]]=1;
	return rey;
}
ju Shi(int lft) {
	ju rey={}; line ln=shi(); rei int i;
	rey.setju(sz,sz);
	for(i=1;i<=sz;++i) if(i!=lft) rey.a[i][i]=1;
	for(i=1;i<=sz;++i) rey.a[i][lft]=ln.a[i];
	return rey;
}
ju Moo(int times) {
	ju rey={}; ju opt={}; int i,d;
	rey.setju(sz,sz); for(i=1;i<=sz;++i) rey.a[i][i]=1; 
	cin>>str>>str;
	while(1) {
		cin>>str;
		if(str=="}") break;
		else if(isnum(str[0])) { opt=Moo(change(str)); while(rey.height!=sz) rey.addhang(),rey.addlie(); rey=rey*opt; }
		else { if(!Names.count(str)) { Names[str]=++sz,d=sz,ans.addlie(); rey.addhang(),rey.addlie(),rey.a[sz][sz]=1; }
			else d=Names[str];
			cin>>str; opt=Shi(d); rey=rey*opt; }
	}
	rey=kuai(rey,times);
	return rey;
}
int main()
{
//	freopen("cowbasic.in","r",stdin);
//	freopen("cowbasic.out","w",stdout);
	rei int d;
	ans.setju(1,1),ans.a[1][1]=1;
	while(1) {
		cin>>str;
		if(str=="RETURN") {
			cin>>str,d=Names[str];
			printf("%lld",ans.a[1][d]);
			return 0;
		} else if(isnum(str[0])) {
			opt=Moo(change(str));
			ans=ans*opt;
		} else {
			if(!Names.count(str))
				Names[str]=++sz,d=sz,ans.addlie();
			else d=Names[str];
			cin>>str;
			opt=Shi(d);
			ans=ans*opt;
		}
	}
}
```
