# 题解：P17800 [CXOI R7-D] 使一颗心不免哀伤
## 题意与初步分析
构造一棵 $n$ 个点的有根树，使得每一条从根结点到叶子结点的简单路径经过的所有点的编号异或和都为 $x$。

直接先定死构造的是一条链，或有一个二叉的节点。

这是 $n=10,x=14$ 我的构造。
![](https://cdn.luogu.com.cn/upload/image_hosting/d4q070gu.webp)
## 发现

可以很明显的看到两边子树的异或和相等，并且再异或上主链正好是 $x$。


然后发现了一件事：两边子树的异或和相等说明子树的总异或和为 $0$。当把子树的总集合确定时可以随意调换位置，使子树的贡献调到想要的值。

先看看子树的贡献。发现只要是集合选出若干个的异或和都可以。

问题变成如何找到这样的集合。其实到这里就很简单了。
## 构造
一种方法是 $1,2,4,8,\dots$ 在加几个数，但似乎也要分类讨论。

我是直接按 $n$ 模 $4$ 分类。直接看代码其实更明白一点。

设 $s=1\oplus 2\oplus 3\oplus \dots \oplus n$。
前面说的集合为 $A$。
- $n \equiv 0 \pmod{4}$
    $$s=n,A=\{1,2,\dots,n-1\}$$
- $n \equiv 1 \pmod{4}$
    $$s=1,A=\{2,3,\dots,n\}$$
- $n \equiv 2 \pmod{4}$
   $$s=n+1,A=\{2,3,\dots,n-1\}$$
- $n \equiv 3 \pmod{4}$
    $$s=0,A=\{2,3,\dots,n-2\}$$
这样能符合条件。
::::info[代码（压行后也有 711B）]
````
#include<bits/stdc++.h>
using namespace std;
#define N 100005
int f[N],n,x,l,r,T,i;
int main(){
	cin>>T;
	while(T--){
		cin>>n>>x;
		if(n%4==0){
			f[n]=0;l=r=n;x^=n;
			for(i=n-1;i>=1;i--){
				if((x^i)<x)f[i]=l,l=i,x^=i;
				else f[i]=r,r=i;
			}
		}else if(n%4==1){
			f[1]=0;l=r=1;x^=1;
			for(i=n;i>=2;i--){
				if((x^i)<x&&(i!=3||x!=2)||(i==3&&x==1))f[i]=l,l=i,x^=i;
				else f[i]=r,r=i;
			}
		}else if(n%4==2){
			f[1]=0,f[n]=1;l=r=n;x^=1^n;
			for(i=n-1;i>=2;i--){
				if((x^i)<x&&(i!=3||x!=2)||(i==3&&x==1))f[i]=l,l=i,x^=i;
				else f[i]=r,r=i;
			}
		}else if(n%4==3){
			f[1]=0,f[n-1]=1,f[n]=n-1;l=r=n;
			for(i=n-2;i>=2;i--){
				if((x^i)<x&&(i!=3||x!=2)||(i==3&&x==1))f[i]=l,l=i,x^=i;
				else f[i]=r,r=i;
			}	
		}
		if(x)cout<<"No\n";
		else{
			cout<<"Yes\n";
			for(i=1;i<=n;i++)cout<<f[i]<<" ";
			cout<<"\n";
		}
	} 
	return 0;
}
````
::::
## 后文
考虑一下为什么开头会不会定死一些可以的情况。

设 $k$ 为满足 $2^k\le n$ 的最大值。

若 $n\le 3$ 都没有问题。

若 $n=2^k$ 能构造 $2^k\le x\le 2^{k+1}-1$。这也很好证明这是理论的范围。因为 $n$ 一定在主链上，无论有其他的异或都不会等于 $n$。

若 $n\ne 2^k$ 能构造 $1\le x\le 2^{k+1}-1$。

也就是说这些范围内的均能由上述方法构造，因此上述方法没有问题。
