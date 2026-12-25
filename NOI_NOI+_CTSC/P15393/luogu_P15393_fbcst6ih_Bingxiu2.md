有趣的简单题。

为了方便书写，先定义乘法，$A \times 0=0,A \times k=A+(A \times (k-1)),A \times -k=-(A \times k)$，其中 $A \in S,k \in \mathbb{Z^+}$；设在做 FWT 前的序列为 $G_0,G_1,\cdots,G_{2^n-1}$。

首先可以直接做一遍 FWT，这样每个值 $F'_T=2^nG_T$，于是直接从 $p$ 开始往左依次判断每个值是否为 $0$ 即可。这样要进行 $n2^n$ 次加法，显然不行。

考虑 $p=2^n-1$ 的情况，发现可以把 FWT 改成从高位往低位做，这样做一次最高位的就可以直接判断右半边是否全为 $0$。

然后还可以再优化一下，先判断是否右半边全为 $0$（$[A-B=0]$ 可以直接用 `A==B` 来判断而不使用加法），如果不全为 $0$ 则只需要计算右半边，否则只需要计算左半边，于是加法次数为 $T(2^n) \le 2^{n-1}+T(2^{n-1}) \le 2^n-1$。

根据这个提示，可以发现 $p \neq 2^n-1$ 的时候同样也可以从大往小做 FWT，不过要改一下。

分类讨论。假设正在判断长度为 $2^k$ 的区间，为了方便这里认为该区间为 $[0,2^k-1]$，$p$ 也对应平移。

1. 如果 $p \ge 2^k-1$，直接用前面的算法，需要 $2^k-1$ 次加法；
2. 如果 $p \le 2^{k-1}-1$，直接用 FWT 计算左边做一轮 FWT 的结果，然后递归到长度为 $2^{k-1}$ 的区间；
3. 如果 $2^{k-1} \le p \lt 2^k-1$，首先对右边做一轮 FWT，然后递归计算右边，接着如果右边在 $p$ 及之前全为 $0$ 再判断左边是否全为 $0$，若全为 $0$ 直接返回 $0$，否则对左边做一轮 FWT，然后递归计算左边。（实际写代码时我为了方便选择先把一整轮 FWT 都做完然后再判断）。

然后就过了，这里证明一下加法次数足够：  
假设一个长度为 $2^k$ 的区间在返回 $0$ 时至多总共用了 $f_k$ 次加法，返回不为 $0$ 时至多总共用了 $g_k$ 次加法。  
根据上面的过程，列出式子：  
1. $f_1=0,g_1=1$；
2. $f_k \le \max\{0,2^{k-1}+f_{k-1},2^{k-1}+f_{k-1}+0\}=2^{k-1}+f_{k-1} \le 2^k-2$；
3. $g_k \le \max\{2^k-1,2^{k-1}+g_{k-1},2^{k-1}+g_{k-1},2^{k-1}+f_{k-1}+2^{k-1}+2^k-1\} \le \frac{5}{8}2^{k+2}-3$。

按照我那种偷懒的写法会得到 $g_k \le \max\{2^k-1,2^{k-1}+g_{k-1},2^k+g_{k-1},2^k+f_{k-1}+2^k-1\} \le \frac{5}{8}2^{k+2}-3$（所以最坏情况实际上总加法次数还是一样的）。

:::info[[AC 记录](https://www.luogu.com.cn/record/263328574)]
AC Code:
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
S U,V;
inline S FWT(int n,S* f,int p,int l,int r,int w){
	if(l>p) return emptyinfo;
	if(w==2){
		if(p>=r&&!(f[l]==f[r])) return f[l]==emptyinfo?-f[r]:f[r]==emptyinfo?f[l]:f[l]+(-f[r]);
		else if(p>=l&&!(f[l]==-f[r])) return f[l]==emptyinfo?f[r]:f[r]==emptyinfo?f[l]:f[l]+f[r];
		else return emptyinfo;
	}
	bool flag1=0,flag2=0;
	int _=w>>1;
	S E;
	for(int j=l,__=l|_;j<__;++j) if(!(f[j]==f[j|_])){flag1=1;break;}
	for(int j=l,__=l|_;j<__;++j) if(!(f[j]==-f[j|_])){flag2=1;break;}
	for(int j=l,__=l|_;j<__;++j) U=f[j],V=f[j|_],f[j]=(U==-V?emptyinfo:U==emptyinfo?V:V==emptyinfo?U:U+V),f[j|_]=(U==V?emptyinfo:U==emptyinfo?-V:V==emptyinfo?U:U+(-V));
	if(p>=(l|_)&&flag1){E=FWT(n,f,p,l|_,r,w>>1);if(!isempty(E)) return E;}
	if(p>=l&&flag2){E=FWT(n,f,p,l,r^_,w>>1);if(!isempty(E)) return E;}
	return emptyinfo;
}
S solve(int n, S* f, int p){
	int w=(1<<n),W=(w>>1),L=0,R=w-1;
	S u,v;
	if(p==w-1){
		for(int i=w,_=W;i>=2;i>>=1,_>>=1){
			bool flag=0;
			for(int j=L,__=L+_;j<__;++j) if(!(f[j]==f[j|_])){flag=1;break;}
			if(flag){L+=_;for(int j=L;j<=R;++j) f[j]=f[j^_]+(-f[j]);}
			else{R-=_;for(int j=L;j<=R;++j) f[j]=f[j]+f[j^_];}
		}
		return f[L];
	}
	else{
		return FWT(n,f,p,0,w-1,w);
		/*
		for(int i=w,_=W;i>2;i>>=1,_>>=1) for(int j=0;j<=p;j+=i) for(int k=j,__=(j|_);k<__;++k) u=f[k],v=f[k|_],f[k]=(u==-v?emptyinfo:u+v),f[k|_]=(u==v?emptyinfo:u+(-v));
		for(int i=p;~i;--i){
			if(i&1){if(!(f[i]==f[i^1])) return f[i^1]+(-f[i]);}
			else{if(!(f[i]==-f[i^1])) return f[i]+f[i^1];}
		}
		return emptyinfo;
		*/
	}
}
```
:::
