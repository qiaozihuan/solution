我来写一个本质不相同的做法，分讨可能会少一点。

#define $ALL$ $n*(n-1)/2$

首先需要把总贡献拆成每个点对之间的贡献，然后我们现在只关注两个数 $p_a,p_b(a<b)$，**注意我们关注的并不是两个数的位置最终是什么数到达，而是这两个数最终到达的位置**，这两个数之间的贡献贡献要么是 $1$，要么是 $0$，这取决于 $p_a,p_b$ 最终到达的位置和 $p_a,p_b$ 之间的相对大小关系。

那么贡献只与 $n,k$ 以及两个数的初始位置和他们之间的相对大小关系有关。设若初始 $p_a<p_b$ 时最后贡献逆序对的方案数是 $num0$，若初始 $p_a>p_b$ 时最后贡献逆序对方案数的是 $num1$，那么肯定有 $num0+num1=ALL^k$。

那么我们打出 $n,k$ 相同时，$num0$ 关于 $a,b$ 这两个位置的表，我们会发现有两个性质

1. $num0$ 的大小只与 $b-a$ ，即 $a,b$ 之间的距离相关。
2. $num0$ 的大小关于 $b-a$ 是一个一次函数。

设 $cnt_{dis}(dis>0)$ 为当 $b-a=dis$ 时 $num0$ 的大小，$cnt_{dis}(dis<0)$ 为当 $b-a=-dis$ 时 $num1$ 的大小，那么有 $cnt_{dis}+cnt_{-dis}=ALL^k$。

上面的性质可以形式化地可以写成，$cnt_{dis}=a\times dis+b$。

那么我们发现我们只需要 $cnt_1$ 和 $cnt_2$，我们就能直接求出 $cnt_x$。

考虑矩阵乘法，记录当前 $ALL^k,cnt_1,cnt_2$ ，枚举第 $k$ 步的交换情况即可写出转移方程。

具体来说，在第 $t$ 次矩阵乘法的过程中我们已经知道了 $ALL^{t-1},cnt_1,cnt_2$，那么我们就相当于知道了在 $n=n,k=t-1$ 情况下的 $cnt_x$，那么枚举在第 $t$ 步交换的位置即可知道第 $t$ 步时初始位于 $1/2$ 的两个值 $p_1/p_2(p_1<p_2)$ 会交换到什么地方，及其之间的距离。

如果不会的话可以看看代码，代码的注释很清楚。

算答案是简单的，可以用两个树状数组，复杂度 $O(n
\log n+27\log k)$。

性质具体证明应该可以通过数学归纳法。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+5,mod=1e9+7;
int n,k;
int p[N];
void upd(ll &x,ll y){
	x+=y;
	if(x>=mod)x-=mod;
	if(x<0)x+=mod;
}
struct matrix{
	ll a[3][3];//all,cnt1,cnt2
	matrix operator*(const matrix &rhs){
		matrix re;
		memset(re.a,0,sizeof(re.a));
		for(int i:{0,1,2})for(int j:{0,1,2})for(int k:{0,1,2})upd(re.a[i][j],a[i][k]*rhs.a[k][j]%mod);
		return re;
	}
}base,BASE;
matrix qpow(matrix x,int c){
	matrix re=BASE;
	while(c>0){
		if(c&1)re=re*x;
		x=x*x;c>>=1;
	}
	return re;
}
void solve(int who,ll key,ll len){//给谁贡献，贡献key*cnt_len
	assert(len!=0);
	if(len<0){
		upd(base.a[0][who],key);
		solve(who,-key,-len);
		return;
	}
	upd(base.a[1][who],key);
	upd(base.a[2][who],(len-1)*key%mod);
	upd(base.a[1][who],-(len-1)*key%mod);
}
ll calc(int x){
	return 1LL*x*(x-1)/2%mod;
}
int lowbit(int x){
	return x&(-x);
}
ll ALL,B,K;
struct BNIT{
	ll tree[N];
	void add(int x,ll key){
		while(x<=n)upd(tree[x],key),x+=lowbit(x);
	}
	ll qry(int l,int r){
		ll re=0;
		while(r>0)upd(re,tree[r]),r-=lowbit(r);
		l--;while(l>0)upd(re,-tree[l]),l-=lowbit(l);
		return re;
	}
}bnt1,bnt2;//维护cnt，维护 \sum dis 
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	for(int i:{0,1,2})BASE.a[i][i]=1;
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>p[i];
	base.a[0][0]=calc(n);
	solve(1,1,-1);//1与2交换
	for(int i=3;i<=n;i++){
		solve(1,1,-i+2);//1与i交换
		solve(1,1,i-1);//2与i交换
	}
	solve(1,calc(n-2),1);//其他
	
	solve(2,1,-2);//1与3交换
	for(int i=4;i<=n;i++){
		solve(2,1,-i+3);//1与i交换
		solve(2,1,i-1);//3与i交换
	}
	solve(2,1,1);//1与2交换
	solve(2,1,1);//2与3交换
	solve(2,calc(n-2),2);//其他
//	cout<<"!!"<<k<<'\n';
	matrix ans=qpow(base,k);
	ALL=ans.a[0][0];B=ans.a[0][1];K=ans.a[0][2];
	upd(K,-ans.a[0][1]);upd(B,-K);//cntx=K*x+B
//	cout<<ans.a[0][0]<<" "<<ans.a[0][1]<<" "<<ans.a[0][2]<<'\n';
	ll anss=0;
	for(int i=2;i<=n;i++){
		bnt1.add(p[i-1],1);
		bnt2.add(p[i-1],i-1);
		upd(anss,bnt1.qry(1,p[i])*(B+K*i%mod)%mod);
		upd(anss,K*-bnt2.qry(1,p[i])%mod);
		
		upd(anss,bnt1.qry(p[i],n)*ALL%mod);
		upd(anss,-bnt1.qry(p[i],n)*(B+K*i%mod)%mod);
		upd(anss,K*bnt2.qry(p[i],n)%mod);
	}
	cout<<anss;
	return 0;
}
```
