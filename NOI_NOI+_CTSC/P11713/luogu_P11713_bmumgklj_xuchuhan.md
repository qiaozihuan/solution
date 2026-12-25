本题最重要的观察是，原序列的答案等于其线性基的答案。设线性基大小为 $\dim(V)$。

根据线性基的性质，线性基里面的元素可以任意支配最后的异或值。对于一个具体的异或值，其在线性基外面的数可以任意选择选或不选，方案数为 $2^{n-\dim(V)}$。而在线性基外面的数选定之后，线性基内部的数的选择方案就唯一确定了。也就是说对于每一个线性基能异或出来的值，其出现次数都是 $2^{n-\dim(V)}$，是相同的。所以线性基的答案是可以等价替换原序列的答案的。

然后我们注意到一个很有用的性质「最终答案小于 $2^{63}$」。那么我们知道大概的数据级别是 $a_i<2^{\frac{63}{k}}$。因为最后要算 $k$ 次方的期望。

那么 $k$ 越大，$a_i$ 的级别就越小。

当 $k\ge 3$ 的时候，$a_i$ 大致不会超过 $2^{21}$。这个时候 $\dim(V)\le 21$，那么我们暴力枚举线性基内每个数选或不选，暴力去算其异或值的 $k$ 次方的复杂度是可以接受的。可以做到 $\mathcal{O(2^{\dim(V)})}$。

然后考虑 $k$ 较小的情况，不妨先考虑 $k=1$,把最终的式子写出来。

$$x=\sum_{i}X_i2^i$$

即将其拆成二进制分解的形式，$X_i$ 为其第 $i$ 位的系数。那么其期望为：

$$E(x)=\sum_i E(X_i)2^i$$

这个是容易算的，对于某一位 $i$，如果存在线性基里面的数第 $i$ 位为 $1$，那么最终的第 $i$ 位为 $0$ 或 $1$ 的概率是均等的，均为 $\frac{1}{2}$，则 $E(X_i)=\frac{1}{2}$。否则所有线性基这一位均为 $0$，最后一定有 $X_i=0,E(X_i)=0$。对于每一位单独算贡献即可。

最后考虑 $k=2$。还是写出期望式子：

$$E(x^2)=\sum_i\sum_jE(X_iX_j)2^{i+j}$$

同理我们也只用讨论 $E(X_iX_j)$ 的贡献。然后枚举 $i,j$ 按位算贡献即可。对于每个 $i,j$，我们只看线性基里面的数在这两位上的值 $(u,v)$，总共有 $\dim(V)$ 组 $(u,v)$。

- $u=v=0$ 的组显然是无用的，它们不影响任何异或结果，将其排掉。对于剩下的组进行考虑。
- 没有剩下有效组，即所有组都是 $u=v=0$，那么最后的异或结果肯定也是 $X_i=X_j=0$，则 $E(X_iX_j)=0$。
- 只剩下了 $(u,v)=(1,1)$，那么 $(u,v)$ 同时改变，有均等的概率同时变为 $0/1$，那么 $E(X_iX_j)=\frac{1}{2}$。
- 只剩下 $(u,v)=(1,0)$ 或只剩下 $(u,v)=(0,1)$。其中的一位始终为 $0$，那么 $E(X_iX_j)=0$。
- 其余情况。$(0,1),(1,0),(1,1)$ 至少存在两种状态。显然可以借助其中两种状态独立反转 $u,v$ 种的任意位，那么出现 $(0,0),(1,0),(0,1),(1,1)$ 的概率是均等的，有 $E(X_iX_j)=\frac{1}{4}$。

综上讨论完毕，这样 $E(x^2)$ 也是可以暴力算位贡献的了。于是我们处理完了 $k$ 的所有情况。

数比较大，比较稳妥的方法是使用 `__int128`。对于小数处理比较繁琐但是是 naive 的，在此不提。

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define LD long double
using namespace std;
const int N=1e5+5,M=(1<<22)+5,S=1104;
int n,k,m;
i128 a[N],p[N],b[N],f[M];
inline i128 read(){
    i128 x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();
    return x*f;
}
void write(i128 x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
    return;
}
void ins(i128 x){
	for(int i=65;i>=0;i--){
		if(!(x>>i&1))continue;
		if(p[i])x^=p[i];
		else return p[i]=x,void();
	}
	return;
}
int lb(int x){return x&(-x);}
void sol1(){
	for(int i=0;i<=65;i++)if(p[i])b[m++]=i;
	i128 ans=0;
	for(int i=1;i<(1<<m);i++){
		f[i]=f[i^lb(i)]^p[b[__lg(lb(i))]];
		i128 tmp=f[i]*f[i]*f[i];
		if(k>=4)tmp*=f[i];
		if(k>=5)tmp*=f[i];
		ans+=tmp;
	}
	i128 t=ans;
	ll d=1ll<<m,q=t/d,r=t%d;
	LD res=(LD)q+1.0*(LD)r/(LD)d;
	cout<<defaultfloat<<setprecision(S)<<res;
	return;
}
void sol2(){
	i128 res=0,ans=0;
	for(int i=0;i<=65;i++)res|=p[i];
	for(int i=0;i<=65;i++)if(res>>i&1){
		i128 tmp=1;
		for(int j=1;j<=i;j++)tmp*=2;
		ans+=tmp;
	}
	write(ans/2);
	if(ans%2==1)cout<<".5";
	return;
}
void sol3(){
	i128 ans=0;
	for(int i=0;i<=65;i++){
		for(int j=0;j<=65;j++){
			if(i+j>=128)continue;
			bool f1=0,f2=0,f3=0;
			for(int k=0;k<=65;k++){
				if(!p[k])continue;
				int u=(p[k]>>i)&1,v=(p[k]>>j)&1;
				if(!u&&!v)continue;
				if(u&&v)f1=1;
				else if(u)f2=1;
				else f3=1;
			}
			int tmp=f1+f2+f3,res=0;
			i128 pw=1;
			if(!tmp)continue;
			else if(tmp==1)res=(f1?2:0);
			else res=1;
			for(int k=1;k<=i+j;k++)pw=pw*2;
			ans+=res*pw;
		}
	}
	write(ans/4);
	if(ans%4==1)cout<<".25";
	else if(ans%4==2)cout<<".5";
	else if(ans%4==3)cout<<".75";
	return;
}
int main(){
	cin>>n>>k;
	for(int i=1;i<=n;i++)a[i]=read(),ins(a[i]);
	if(k>=3)sol1();
	else if(k==1)sol2();
	else sol3();
	return 0;
}
```
