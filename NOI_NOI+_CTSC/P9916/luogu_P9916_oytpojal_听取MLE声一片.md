验题人题解。

考虑到我们要在一个整个区间内找到一个负数，很自然想到二分。

设当前询问区间的左右端点分别为 $l$，$r$，$mid=\frac{l+r}{2}$。二分成两个区间 $[l,mid]$ 和 $[mid+1,r]$，分别称为左区间和右区间。设左区间的区间乘积为 $x$，考虑判断 $x$ 的符号来判断负数的位置。

我们知道区间内包含一个负数的充要条件是区间乘积为负，全是正数的充要条件是乘积为正，考虑通过这个性质来二分。

如果当前 $Q=0$，那么直接询问 $x$ 的正负性即可确定负数在左区间还是右区间。如果 $x$ 为负，则负数在左区间，反之在右区间。

所以问题就变成如何处理 $Q$ 在非零时的情况。

对于等式 $a\times b=c$，如果我们知道 $a$ 和 $c$ 的符号，那么我们就可以知道 $b$ 的符号。具体的，如果 $a$，$c$ 同号，则 $b$ 为正；如果 $a$，$c$ 异号，则 $b$ 为负。

这样，我们就可以通过类似于 $Q$ 乘上 $x$ 来确定 $x$ 的符号。

我们把之前询问的所有操作都再拼上一个当前询问左区间，那么这些的贡献就是 $Q\times x$。再加上原来就有的 $Q$，也就是 $Q'=Q+Q\times x=Q\times (x+1)$，我们可以查询 $Q'$ 的正负性。

已知 $Q$ 和 $Q'$ 的正负性，就可以推出 $x$ 的正负性了。

推断出 $x$ 的正负性就可以继续二分了。

另外的，如果 $Q'=0$，因为 $Q$ 非零，所以 $x+1=0$，这说明左区间为负，同时再按照 $Q=0$ 继续处理即可。

分析一下操作次数，第 $i$ 层的个数是前 $i-1$ 层的个数和。其中第 $1$ 层对应 $Q=0$，其个数为 $1$，所以前 $i$ 层的个数总和即为 $2^{i-1}$。

设 $t=\lceil \log_2 n \rceil$，最劣情况是层数卡满为 $t$，总操作数最大值即为 $2^{t-1}$。

对于操作集合，最大情况是每个二分区间都取到，打表发现这个值为 $n-1$。

```
#include<iostream>
#include<cstdio>
#include<cmath>
#include<string>
#include<cstring>
#include<algorithm>
#include<queue>
#include<stack>
#include<vector>
#include<map>
#include<set>
#include<bitset>
#include<ctime>
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
const int N=201;
void print(int l,int r,int fl=0){
	for(int i=l;i<=r;i++)cout<<i<<' ';
	if(fl)cout<<endl; 
}
char get(){
	char ch;
	cin>>ch;
	return ch;
}
int L[N],R[N],len[N],sum;
char sign;
vector<vector<int>>e,E;
int n,k,sm;
void push(vector<int>u){
	int sum=0;
	for(int v:u)
		sum+=len[v];
	cout<<"? "<<sum<<endl;
	for(int v:u)
		print(L[v],R[v]);
	cout<<endl;
}
void solve(int l,int r,int d){
	if(l==r){
		cout<<"! "<<l<<endl;
		return;
	}
	vector<int>ret;
	E.clear();
	int mid=(l+r-1)>>1;
	L[d]=l;
	R[d]=mid;
	len[d]=R[d]-L[d]+1;
	if(d==1){
		e.clear();
		ret.clear();
		ret.push_back(1);
		e.push_back(ret);
		cout<<"? "<<len[1]<<endl;
		print(L[1],R[1],1);
		sign=get();
		if(sign=='-')
			solve(l,mid,d+1);
		else solve(mid+1,r,d+1);
		return;
	}
	char ch;
	for(vector<int> u:e){
		u.push_back(d);
		E.push_back(u);
		push(u);
		ch=get();
	}
	for(vector<int> u:E)
		e.push_back(u);
	if(ch==sign){
		sign=ch;
		solve(mid+1,r,d+1);
		return;
	}
	if(ch=='0'){
		sign=ch;
		solve(l,mid,1);
		return;
	}
	sign=ch;
	solve(l,mid,d+1);
}
void Solve(){
	cin>>n>>k>>sm;
	solve(1,n,1);
}
int main()
{
	int T;
	cin>>T;
	while(T--)
		Solve();
	return 0;
}

// orz nrd

```
