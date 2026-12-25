# 题目描述

给定一个长度为 $N$ 的水晶序列 $a_i$，静态多次询问：  
将 $[L,R]$ 区间中的元素随机重排，所形成的极长同色段数目的期望是多少？

$1\le N,Q \le 10^5$。

# 算法分析
静态区查，使用莫队，考察插入/删除一个颜色为 $u$ 的新元素对答案的影响。

## 插入
设 $d(u)$ 为插入前 $u$ 出现的次数，$L$ 为插入前区间的长度。

$Ans\to Ans+(\frac{L-d(u)\choose 2}{L\choose 2}+\sum_{v\neq u} \frac{d(v)\choose 2}{L\choose 2})\times \frac{L-1}{L+1}$。

这段转移对应插到中间去，形成一个新的同色段，或者把一个别的同色段拆开:

$Ans\to Ans+\frac{L-d(u)}{L}\times \frac{2}{L+1}$。

这个就是在左右边界形成一个新的同色段。

## 删除
删除是插入的逆运算，改成减法即可。

## 示例代码
设 $N,Q$ 同阶，则时间复杂度：$O(N\sqrt{N})$。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
const int NR=1e5+5,M=998244353;
int n,q,a[NR],l[NR],r[NR],z[NR],JC[NR],CNT[NR],nJC[NR],ans[NR],inv[NR],inv2[NR];
int qp(int a,int b=M-2,int res=1){
	while(b){
		if(b&1)res=(res*a)%M;
		a=(a*a)%M;
		b>>=1;
	}
	return res;
}
int C(int a,int b){
	if(a<b)return 0;
	if(a<0||b<0)return 0;
	if(a==b)return a;
	return JC[a]*nJC[b]%M*nJC[a-b]%M;
}
int A(int a,int b){
	if(b==2){
		if(a>=2)
		return (a*(a-1))%M;
		return 0;
	}
	return C(a,b)*JC[b]%M;
}
int Len=0,Ans=0,Sum=0;
void Add(int u) {
	if(Len==0) Ans=(Ans+1)%M;
	else {
		if(Len>=2){
		int v=(Len-1)*inv[Len+1]%M;
		Ans=(Ans+A(Len-CNT[u],2)*inv2[Len]%M*v%M)%M;
		int s=Sum-A(CNT[u],2)+M;s%=M;
		Ans=(Ans+s*inv2[Len]%M*v%M)%M;
		}
		Ans=(Ans+(Len-CNT[u])*inv[Len]%M*2%M*inv[Len+1]%M)%M;
		
	}
	Sum-=A(CNT[u],2);
	CNT[u]++;
	Sum+=A(CNT[u],2);
	Len++;
}
void Del(int u){
	Sum-=A(CNT[u],2);
	CNT[u]--;
	Sum+=A(CNT[u],2);
	Len--;
	if(Len==0) Ans=(Ans-1)%M;
	else {
		if(Len>=2){
			int v=(Len-1)*inv[Len+1]%M;
			Ans=(Ans-A(Len-CNT[u],2)*inv2[Len]%M*v%M+M)%M;
			int s=Sum-A(CNT[u],2)+M;s%=M;
			Ans=(Ans-s*inv2[Len]%M*v%M+M)%M;
		}
		Ans=(Ans-(Len-CNT[u])*inv[Len]%M*2%M*inv[Len+1]%M+M)%M;
	}
}
const int K=333;
bool cmp(int i,int j) {
	if(l[i]/K!=l[j]/K)return l[i]/K<l[j]/K;
	return ((l[i]/K)&1)?(r[i]>r[j]):(r[i]<r[j]);
}
void work(){
	cin>>n>>q;
	rep(i,1,n)inv[i]=qp(i),inv2[i]=qp(A(i,2));
	rep(i,1,n)cin>>a[i];
	rep(i,1,q)cin>>l[i]>>r[i],z[i]=i;
	sort(z+1,z+q+1,cmp);
	int L=1,R=0;
	Ans=0;Len=0;Sum=0;
	rep(i,1,n)CNT[i]=0;
	rep(I,1,q){
		int i=z[I];
		while(R<r[i])Add(a[++R]);
		while(L>l[i])Add(a[--L]);
		while(R>r[i])Del(a[R--]);
		while(L<l[i])Del(a[L++]);
		ans[i]=Ans;
	}
	rep(i,1,q)cout<<ans[i]<<'\n';
}
signed main() {
	ios::sync_with_stdio(0),cin.tie(0);
	JC[0]=1;
	rep(i,1,100000)JC[i]=(JC[i-1]*i)%M,nJC[i]=qp(JC[i]);
	int T;
	cin>>T;
	while(T--)work();
	return 0;
}
```
