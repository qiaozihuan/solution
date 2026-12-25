# [P3307](https://www.luogu.com.cn/problem/P3307)   

首先将题目分成两部分，一部分是计算珠子种类数，一部分是计算项链个数。      

先考虑珠子种类数。题目条件是三个数互质，我们令 $f_i$ 表示三个数都是 $i$ 的倍数的无序三元组个数，则答案就是 $\sum{f_i\mu(i)}$。而 $f(i)$ 相当于在 $\lfloor\frac{a}{i}\rfloor$ 内选无序三元组，这也是好求的，考虑对有序三元组，有序二元组，有序一元组容斥，得到 $\frac{x^3+3x^2+2x}{6}$，其中 $x=\lfloor\frac{a}{i}\rfloor$。这里可以用整除分块加速计算（我懒所以没写）。     

令珠子种类数为 $m$，则项链个数可以使用 Burnside 引理计算，即 $\frac{1}{n}\sum_{g\in G}{|X^g|}$，$G$ 是由循环操作构成的置换群，则对于一个旋转 $k$ 格的循环操作，分为了 $\gcd(k,n)$ 个等价类，容易发现这些等价类是相邻的，于是就是长为 $\gcd(k,n)$，颜色数为 $m$ 且相邻不同的环个数。       

令长为 $x$ 的环个数为 $f(x)$，考虑第 $x-1$ 个珠子与第一个珠子颜色是否相同，有 $f(x)=m(m-1)f(x-2)+(m-2)f(x-1)$，经过神秘的找规律可以发现 $f(x)=(m-1)^x+(-1)^x(m-1)$。     

需要注意 $n$ 会比模数大，这时候求 $n$ 的逆元会出问题，所以应该在 $MOD^2$ 下做计算。      

代码：    

```cpp
#include<bits/stdc++.h>
#define int long long
#define MOD 1000000014000000049ll
using namespace std;
int fst(int X,int Y){
	int ret=0,bse=X%MOD;
	while(Y){
		if(Y%2==1)ret=(ret+bse)%MOD;
		bse=(bse+bse)%MOD;
		Y/=2;
	}
	return ret;
}
int fstp(int X,int Y){
	int ret=1,bse=X%MOD;
	while(Y){
		if(Y%2==1)ret=fst(ret,bse);
		bse=fst(bse,bse);
		Y/=2;
	}
	return ret;
}
int T,n,a,m,ans,k1,k2,k3,k4,k5,k6,k7,k8,k9,ny6;
int pri[5000003],totp,g[10000003];
short miu[10000003];
char isp[10000003];
int stk[5003][2],tot;
int f(int X){
	if(X%2==0)return (fstp(m-1,X)+(m-1))%MOD;
	return (fstp(m-1,X)-((m-1)%MOD)+MOD)%MOD;
}
void dfs(int now,int val,int phi){
	if(now==tot+1){
		ans=(ans+fst(f(n/val),phi))%MOD;
		return;
	}
	dfs(now+1,val,phi);
	for(int i=1;i<=stk[now][1];i++){
		val=val*stk[now][0];
		phi=phi*stk[now][0];
		if(i==1){
			phi=phi/stk[now][0];
			phi=phi*(stk[now][0]-1);
		}
		dfs(now+1,val,phi);
	}
	return;
}
int G(int X){
	X%=MOD;
	int ret=fst(fst(X,X),X);
	ret=(ret+fst(X,X)*3ll)%MOD;
	ret=(ret+X*2ll)%MOD;
	return fst(ny6,ret)%MOD;
}
void calc(){
	for(int i=1;i<=a;i++){
		if(i!=1&&(a/i)==(a/(i-1)))g[i]=g[i-1];
		else g[i]=G(a/i);
	}
	for(int i=1;i<=a;i++)m=(m+miu[i]*g[i])%MOD;
	m%=MOD;
	m+=MOD;
	m%=MOD;
	return;
}
signed main(){
	ios::sync_with_stdio(false);
	ny6=fstp(6,1000000007ll*1000000006ll-1);
	miu[1]=1;
	for(int i=2;i<=10000000;i++){
		if(!isp[i])pri[++totp]=i,miu[i]=-1;
		for(int j=1;j<=totp;j++){
			if(pri[j]*i>10000000)break;
			isp[pri[j]*i]=1;
			miu[pri[j]*i]=miu[i]*-1;
			if(i%pri[j]==0){
				miu[pri[j]*i]=0;
				break;
			}
		}
	}
	cin>>T;
	while(T--){
		cin>>n>>a;
		ans=0;
		m=0;
		calc();
		tot=0;
		k1=n;
		for(int i=1;i<=totp;i++){
			if(pri[i]*pri[i]>k1)break;
			if(k1%pri[i]!=0)continue;
			stk[++tot][0]=pri[i];
			stk[tot][1]=0;
			while(k1%pri[i]==0){
				stk[tot][1]++;
				k1/=pri[i];
			}
		}
		if(k1!=1){
			stk[++tot][0]=k1;
			stk[tot][1]=1;
		}
		dfs(1,1,1);
		if(n%1000000007==0){
			ans/=1000000007;
			n/=1000000007;
		}
		ans=fst(ans,fstp(n,MOD-2));
		ans%=MOD;
		ans+=MOD;
		ans%=MOD;
		ans%=1000000007;
		cout<<ans<<endl;
	}
	return 0;
}
```
