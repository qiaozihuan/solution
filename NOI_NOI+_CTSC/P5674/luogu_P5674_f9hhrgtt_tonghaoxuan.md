**本题解使用了 AI 生成的 LATEX 公式模板。**

## 前言：

众所周知，`DP` 是一个高难度算法，本蒟蒻完全不会，所以带来了一个全新的非`DP`解法，成功闯进了最优解的第一页。

注：本题解中的 $t$ 表示原题目中的 $T$，本题解中的 $T$ 表示一个函数。

## 性质：

打表观察：

```
1 1 2 1 2 2 3 1 2 2 3 2 3 3 4 1 2 2 3 2 3 3 4 2 3 3 4 3 4 4 5 ......
```

排版一下：

```
1 
1 2 
1 2 2 3 
1 2 2 3 2 3 3 4 
1 2 2 3 2 3 3 4 2 3 3 4 3 4 4 5 
......
```

发现每一行长度居然是上一行的两倍，而且前一半总是等于上一行！

因此我们可以只考虑一个长度大于 $10^{1000}$ 的某一行，截取对应长度的前缀就可以得到任意一行！

进一步观察：把每一行从中间分割，后半部分的每一位都等于前半部分对应位置的数加一！

这可太棒了！

我们设：

$z(x)$ 为小于 $x$ 的最大的 $2$ 的非负整次幂（$x$ 要大于 $1$），

$f(x)$ 为这一行第 $x$ 位的值，

可以得到：

$$
f(x)=\begin{cases}1&(x=1)\\f(x-z(x))+1&(x>1)\end{cases}
$$

## 倍增+前缀和（或者积）

这又有什么用呢？

我们设：

$$
S(x)=\sum_{i=1}^{2^x}f(i)
$$

$$
T(x,y)=\prod_{i=1}^{2^x}[f(i)+y]
$$

根据 $f(x)$ 的性质就可以得出递推式：

$$
\begin{align*}S(x)&=\sum_{i=1}^{2^{(x-1)}}f(i)+\sum_{i=2^{(x-1)}+1}^{2^x}f(i)\\&=S(x-1)+[S(x-1)+2^{(x-1)}]\\&=2\cdot S(x-1)+2^{(x-1)}\end{align*}
$$

$$
\begin{align*}T(x,y)&=\prod_{i=1}^{2^{(x-1)}}[f(i)+y]\cdot\prod_{i=2^{(x-1)}+1}^{2^x}[f(i)+y]\\&=T(x-1,y)\cdot T(x-1,y+1)\end{align*}
$$

即：

$$
S(x)=\begin{cases}1&(x=0)\\2\cdot S(x-1)+2^{(x-1)}&(x>0)\end{cases}
$$

$$
T(x,y)=\begin{cases}y+1&(x=0)\\T(x-1,y)\cdot T(x-1,y+1)&(x>0)\end{cases}
$$

而这些是可以预处理的，我们就可以用**前缀和**和**前缀积**求出**区间和**和**区间积**了。

## 具体细节：

输入 $l$、$r$，先判断 $l$、$r$ 落在哪一行：

**如果是同一行**就用 $l$ 到这行末尾的和（或者积），加（或者乘）上 $1$ 到 $r$ 的和（或者积），再减去（或者除以）一整行的和（或者积）；

**如果不是同一行**就用 $l$ 到这行末尾的和（或者积），加（或者乘）上所有中间行的和（或者积），最后再加（或者乘）上 $1$ 到 $r$ 的和（或者积）。

注：上文所说的一切操作均在模 $p$ 意义下，因此除法会用到逆元，这里使用费马小定理和快速幂求逆元。

此外，还要处理高精度减法、比较、翻倍、减半的函数。

## 代码：

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int t,p,n;
string x;
int l[5005],r[5005];
int sil,sir;
int ls[5005],sils;
int cb,ans,ant;
int er[5005],S[5005],T[5005][5005];
const int lo=3322;
inline bool dy(int a[],int b[],int &sia,int &sib){
	if(sia>sib)return 1;
	if(sia<sib)return 0;
	for(int i=sia;i>=1;i--){
		if(a[i]>b[i])return 1;
		if(a[i]<b[i])return 0;
	}
	return 0;
}
inline void mu(int a[],int b[],int &sia,int &sib){
	bool bj=0;
	for(int i=1;i<=sia;i++){
		if(i<=sib){
			a[i]-=b[i];
		}
		a[i]-=bj;
		if(a[i]<0){
			a[i]+=10;
			bj=1;
		}else{
			bj=0;
		}
	}
	while(a[sia]==0&&sia>0)sia--;
	return;
}
inline void db(int a[],int &sia){
	bool bj=0;
	for(int i=1;i<=sia;i++){
		a[i]=a[i]*2+bj;
		if(a[i]>9){
			a[i]-=10;
			bj=1;
		}else{
			bj=0;
		}
	}
	if(bj){
		a[++sia]=1;
	}
	return;
}
inline void yy(int a[],int &sia){
	bool bj=0;
	for(int i=sia;i>=1;i--){
		a[i]+=bj*10;
		bj=a[i]%2;
		a[i]=a[i]/2;
	}
	while(a[sia]==0&&sia>0)sia--;
	return;
}
inline int add(int a[],int silsa,int b[],int silsb,int dd,int sj){
	if(silsa==0)return 0;
	int lsa[5005],lsb[5005];
	for(int i=1;i<=silsb;i++){
		lsb[i]=b[i];
	}
	for(int i=1;i<=silsa;i++){
		lsa[i]=a[i];
	}
	int s=0;
	while(1){
		while(dy(lsb,lsa,silsb,silsa)){
			yy(lsb,silsb);
			sj--;
		}
		mu(lsa,lsb,silsa,silsb);
		s=(s+(S[sj]+er[sj]*dd%p)%p)%p;
		dd++;
		if(silsa==0||silsb==0)break;
	}
	return s;
}
inline int tim(int a[],int silsa,int b[],int silsb,int dd,int sj){
	if(silsa==0)return 1;
	int lsa[5005],lsb[5005];
	for(int i=1;i<=silsb;i++){
		lsb[i]=b[i];
	}
	for(int i=1;i<=silsa;i++){
		lsa[i]=a[i];
	}
	int s=1;
	while(1){
		while(dy(lsb,lsa,silsb,silsa)){
			yy(lsb,silsb);
			sj--;
		}
		mu(lsa,lsb,silsa,silsb);
		s=s*T[sj][dd]%p;
		dd++;
		if(silsa==0)break;
	}
	return s;
}
inline int inv(int x){
	int cs=p-2,s=1;
	while(cs){
		if(cs&1)s=(s*x)%p;
		x=(x*x)%p;
		cs>>=1;
	}
	return s;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>t>>p>>n;
	er[0]=1;
	for(int i=1;i<=lo;i++){
		er[i]=(er[i-1]*2)%p;
	}
	S[0]=1;
	for(int i=1;i<=lo;i++){
		S[i]=((S[i-1]<<1)%p+er[i-1])%p;
	}
	for(int i=0;i<=lo;i++){
		T[0][i]=i+1;
	}
	for(int i=1;i<=lo;i++){
		for(int j=0;j+i<=lo;j++){
			T[i][j]=(T[i-1][j]*T[i-1][j+1])%p;
		}
	}
	while(t--){
		cin>>x;
		for(int i=0;i<x.size();i++){
			l[x.size()-i]=x[i]-'0';
		}
		sil=x.size();
		cin>>x;
		for(int i=0;i<x.size();i++){
			r[x.size()-i]=x[i]-'0';
		}
		sir=x.size();
		sils=1;
		ls[1]=1;
		mu(l,ls,sil,sils); 
		cb=0;
		while(dy(l,ls,sil,sils)){
			mu(l,ls,sil,sils);
			mu(r,ls,sir,sils);
			db(ls,sils);
			cb++;
		}
		ans=S[cb];
		ant=T[cb][0];
		ans=(ans-add(l,sil,ls,sils,0,cb)+p)%p;
		ant=ant*inv(tim(l,sil,ls,sils,0,cb))%p;
		if(!dy(r,ls,sir,sils)){
			ans=(ans-S[cb]+p)%p;
			ant=ant*inv(T[cb][0])%p;
			ans=(ans+add(r,sir,ls,sils,0,cb))%p;
			ant=ant*tim(r,sir,ls,sils,0,cb)%p;
			cout<<ans<<' '<<ant<<'\n';
			continue;
		}
		mu(r,ls,sir,sils);
		db(ls,sils);
		cb++;
		while(dy(r,ls,sir,sils)){
			ans=(ans+S[cb])%p;
			ant=ant*T[cb][0]%p;
			mu(r,ls,sir,sils);
			db(ls,sils);
			cb++;
		}
		ans=(ans+add(r,sir,ls,sils,0,cb))%p;
		ant=ant*tim(r,sir,ls,sils,0,cb)%p;
		cout<<ans<<' '<<ant<<'\n';
	}
	return 0;
}
```

## 复杂度分析：

预处理是 $O(\log^2(n))$ 的时间，

单次查询是 $O(\log(n)\cdot \lg(n)$ 的时间，

因此总时间复杂度为 $O(\log^2(n)+t\cdot \log(n)\cdot \lg(n)$，

最坏算上常数大约为 $1.2\times10^8$，但难以跑满。

## 闲聊：

本人认为可以卡常，所有高精度不用十进制而是大一些的 $10^9$ 进制（不确定会不会爆 `long long`）会更快，应该可以跑进 $3.65$ 秒。
