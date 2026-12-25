首先，我们考虑 $m=0$ 的情况，此时只需要用 $1$ 张“亵渎”，答案为：

$$\sum_{i=1}^n i^1$$

接着，我们考虑 $m=1$ 的情况，发现使用第一张“亵渎”时，有 $\sum_{i=1}^{a_1-1}i^2+\sum_{i=a_1+1}^n i^2$ 的贡献，而使用第 $2$ 张亵渎时，局面已经转化成了 $n_2=n-a_1,m=0$ 的情况。

需要注意的是，全局共用 $k$ 为初始的 $m$ 加一。（题目对此的描述并不清晰）

类似地，设 $f_i(n,m,a_1,a_2,a_3,\dots,a_m)$ 为当前怪物最高血量为 $n$，有 $m$ 个为出现的血量，分别为 $a_1,a_2,\dots,a_m$ 时，第 $i$ 张“亵渎”产生的贡献。

则有 $f_{i+1}(n,m,a_1,a_2,\dots,a_m)=f_i(n-a_1,m-1,a_2-a_1,a_3-a_1,\dots,a_m-a_1)$

因此，答案可以转换为 $k$ 一定时， $m$ 种不同情况的局面下的第一张“亵渎”的贡献之和。

而对于第一张“亵渎”，其贡献为 $\sum_{i=1}^n i^k - \sum_{i=1}^m a_i^k$

由于 $\sum_{i=1}^n i^k$ 是关于 $n$ 的 $k+1$ 次多项式，使用拉格朗日插值法计算即可。

需要特判的是从 $n$ 开始的，连续的没有出现的怪物并不会需要使用多余的“亵渎”。

AC 代码如下
```
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;

int const M = 53;
int const P = 1e9+7;

LL n,m;
LL a[M];
LL y[M];

LL ksm(LL base,LL ex){  //快速幂
	LL res=1;
	for(;ex;ex>>=1){
		if(ex&1) res = res*base%P;
		base = base*base%P;
	}
	return res;
}

void prepare(){ //预处理拉插需要的 y 的值 
	for(int i=1;i<=m+3;i++){
		y[i] = y[i-1] + ksm(i,m+1);
		y[i] %= P;
	}
}

LL f(LL k){ // 拉格朗日插值计算答案
	LL res = 0;
	for(int i=1 ;i<=m+3 ;i++){
		LL fz=1 , fm=1;
		for(int j=1 ;j<=m+3 ;j++){
			if(i==j) continue;
			fz = (k-j)%P*fz%P; //注意 (k-j) 可能很大
			fm = (i-j)%P*fm%P;
		}
		res = (res + fz*ksm(fm,P-2)%P*y[i]%P)%P;
	}
	return (res+P)%P;
}

void calc(){
	cin >> n >> m ;
	for(int i=1 ;i<=m ;i++) cin >> a[i] ;
	sort(a+1,a+m+1);
	
	while(m and a[m]==n){ //特判
		m--;
		n--;
	}
	
	prepare();
	
	LL res = 0;
	
	for(int i=1 ;i<=m+1 ;i++){
		//计算第一张“亵渎”的贡献
		res += f(n);
		res %= P;
		for(int j=i ;j<=m ;j++){
			res = (res+P-ksm(a[j],m+1))%P;
		}
		//转换为下一种局面
		for(int j=i+1 ;j<=m ;j++) a[j]-=a[i];
		n -= a[i];
	}
	cout << (res+P)%P <<"\n";
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int T=1;
	cin >> T;
	while(T--) calc();
}
```
