### problem
本题内数组采用 0-index。

给定长度为 $2^k$ 的数组 $A$。
询问相当于给 $l,r,x$，求数组 $A'_i=A_{i\oplus x}$ 的区间 $l,r$ 的颜色段数量，其中 $\oplus$ 是按位异或。
### solution
- 下文称数组 $A$ 的 $x$ 变换表示 $A'_i=A_{i\oplus x}$ 的结果 $A'$，记作 $A^{(x)}$。
- 下文称 $A_{[l,r]}$ 表示数组 $A$ 区间 $[l,r]$ 组成的子数组
- 下文记 $|A|$ 表示数组 $A$ 的长度。
- 下文记 $A+B$ 表示两个数组拼接而成，其结果 $C$ 满足 $|C|=|A|+|B|$ 且 $C_i=\begin{cases}A_i&,i<|A|\\B_{i-|A|}&,i\ge|A|\end{cases}$

考虑如果知道两个区间的答案与左右端点，我们就能维护出合并后的结果了。合并是 $O(1)$ 的，我们只需要找到一个快速求出一个长度为 $2$ 的整数次幂的子数组在所有 $x$ 变换下的信息的方法。

一个长为 $2^k(k\in \mathbb{N^+})$ 的数组 $A$ 可以由左右两侧（$A_{[0,2^{k-1}-1]}$ 和 $A_{[2^{k-1},2^{k}-1]}$）信息合并而成。我们发现（考虑当前左右是否需要交换）：
$$
A^{(x)}=\begin{cases}
(A_{[0,2^{k-1}-1]})^{(x)}+(A_{[2^{k-1},2^{k}-1]})^{(x)}&,x<2^k\\
(A_{[2^{k-1},2^{k}-1]})^{(x-2^k)}+(A_{[0,2^{k-1}-1]})^{(x-2^k)}&,x\ge2^k\\
\end{cases}
$$
可以预处理。
注意到对于一个区间，只有小于其长度的 $x$ 有有效的 $x$ 变换，所以有效信息个数应为所有区间长度之和，即 $O(n\log n)$。

接下来就是查询，要根据 $x$ 的某些位来确定是否交换左右两半，可以记录目前查询的下标偏移量，写起来细节比较多。
### code
我发现一个非常优美的写法：  
将 $(A_{[l,l+2^{t}-1]})^{(x)}$ 的信息存在下标 $N_{t,l+x}$ 处。

考虑合并信息：对于 $(A_{[l,l+2^{t}-1]})^{(x)}$，即 $N_{t,l+x}$。

- 若 $x<2^{t-1}$，则信息为 $(A_{[l,l+2^{t-1}-1]})^{(x)}$ 与 $(A_{[l+2^{t-1},l+2^{t}-1]})^{(x)}$ 的信息拼接，即 $N_{t-1,l+x}$ 与 $N_{t-1,l+x+2^{t-1}}$。
- 若 $x\ge2^{t-1}$，则信息为 $(A_{[l+2^{t-1},l+2^{t}-1]})^{(x-2^{t-1})}$ 与 $(A_{[l,l+2^{t-1}-1]})^{(x-2^{t-1})}$ 的信息拼接，即 $N_{t-1,l+2^{t-1}+x-2^{t-1}}$ 与 $N_{t-1,l+x-2^{t-1}}$。

我们发现，可以总体表示为 $N_{t,l+x}=N_{t-1,l+x}+N_{t-1,(l+x)\oplus2^{t-1}}$，其中加法表示信息拼接。
```
#include<bits/stdc++.h>
using namespace std;
struct node{
	int l,r,ans;
	node operator+(const node&b)const{
		return {l,b.r,ans+b.ans+(b.l!=r)};
	}
}N[19][1<<18];
int a[1<<18];
int T,k,m;
node query(int ql,int qr,int x,int l,int r,int d){
	if(ql<=l&&r<=qr)return N[d][l+x];
	int mid=l+r>>1,t=1<<d-1,s=x&t;
	if(qr<=mid)return query(ql^s,qr^s,x^s,l^s,r^t^s,d-1);
	if(ql>mid)return query(ql^s,qr^s,x^s,l^s^t,r^s,d-1);
	else return query(ql^s,mid^s,x^s,l^s,r^t^s,d-1)+query((mid+1)^s,qr^s,x^s,l^s^t,r^s,d-1);
}
signed main(){
	cin>>T>>k>>m;
	for(int i=0;i<1<<k;i++){
		int x;cin>>x;
		N[0][i]={x,x,0};
	}
	for(int j=1;j<=k;j++){
		for(int i=0;i<1<<k;i++){
			N[j][i]=N[j-1][i]+N[j-1][i^(1<<j-1)];
		} 
	}
	int val=0,lst=0;
	while(m--){
		int op,l,r,x;cin>>op;
		if(op&1)cin>>x,val^=x^(T*lst);
		else{
			cin>>l>>r;l^=(T*lst),r^=(T*lst);
			if(l>r)swap(l,r); 
			cout<<(lst=query(l,r,val,0,~(-1<<k),k).ans+1)<<'\n'; 
		}
	}
} 
```
