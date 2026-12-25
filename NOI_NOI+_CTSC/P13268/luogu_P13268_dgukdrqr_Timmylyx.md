首先可能想到贪心，但是我们发现没有设么特定的策略。

如果朴素地 DP，那么发现转移是平方的。

考虑二分，将问题转化为判定 $mid$ 单位时间能否找到过敏源。

接着对 dp 换维，设 $dp_i$ 表示 $i$ 单位时间的最大找寻范围（最多能从多少个物品中找到过敏源）

换维完成后，转移变得简单了，只需是/否过敏都达成最大值即可，转移式 $dp_i=dp_{i-A}+dp_{i-B}$。

边界条件是 $dp_x=1(x<A)$，因为没有时间判定，所以只能从一个食物中找到过敏源。

直接转移不太好做，考虑转为组合意义，相当于 $i$ 每次可以减 $A$ 或 $B$，小于 $A$ 停止的方案数。

首先注意到 $60$ 次 $B$ 必能通过二分法找到答案，故我们最多减 $60$ 次 $B$。

枚举这个减的次数，设为 $k$。

令 $V=mid-kB$，如果 $V<A$ 直接退出。

否则分讨最后一次减的是 $A$ 还是 $B$。

### A

那么减之前的 $i$ 属于 $[A,2A)$

我们发现我们可以唯一确定出减 $A$ 的次数，设为 $j$。

这种情况的贡献是 $C_{j+k,k}$。

### B

类似的，$i$ 属于 $[A,A+B)$

我们这时只能算出区间了。沿用 $j$ 的定义，设 $j$ 属于 $[L,R]$。

贡献为 $C_{L+k,k}+C_{L+k+1,k}+\dots+C_{R+k,k}$。

设 $S_{R,k}=C_{k,k}+C_{L+k+1,k}+\dots+C_{R+k,k}$，贡献化为 $S_{R,k}-S_{L-1,k}$

如何计算 $S$ 呢？我们使用组合意义，想象 $R+k+1$ 个人中选 $k+1$ 个人，枚举最后一个选择的人前面的全部人的数量，就恰好等于 $S_{R,k}$。

~~如果你理解不了，可以使用小学奥数里面的整数列项暴力展开组合数合并，也可以得到上面的式子~~

所以 $S_{R,k}=C_{R+k+1,k+1}$.

把所有贡献相加就是总方案数 $dp_{mid}$。

但是，我们注意到 $C$ 计算过程中可能爆 long long，所以使用 ~~Python~~ 压位高精即可。

代码（丑陋的模拟赛时代码）：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define bint unsigned __int128
const int M=1e18;
const bint B=1;
int n,a,b;
const int W=7;
struct Bigint{int a[W];};
void cheng(Bigint &a,int n){
    int tg=0;
	for (int i=0; i+1<W; i++){
        bint tmp=a.a[i];
        tmp*=n; tmp+=tg; tg=0;
		if (tmp>=M){
            tg=tmp/M; tmp%=M;
        }
        a.a[i]=tmp;
	}
}
void chu(Bigint &a,int n){
	bint yu=0;
	for (int i=W-1; i>=0; i--){
		yu+=a.a[i];
        if (yu){
		    a.a[i]=yu/n;
		    yu%=n;
		    yu*=M;
        }
	}
}
bint inv[78];
Bigint C(int n,int m){
	Bigint ans; memset(ans.a,0,sizeof(ans.a));ans.a[0]=1; 
	for (int i=n; i>n-m; i--){
		cheng(ans,i);
	}
	for (int i=2; i<=m; i+=3){
		if (i==m)chu(ans,i);
        else if (i==m-1) chu(ans,i*(i+1));
        else chu(ans,i*(i+1)*(i+2));
	}
	return ans;
}
bool check(int mid){
	bint ans=0;
	for (int k=0; k<=60; k++){
		int tmp=mid-k*b;
		if (tmp<a) break;
		int R=(tmp-a)/a;
		int L=max(0ll,(tmp-b)/a);
		Bigint tmpp=C(R+k,k);
		for (int i=W-1; i>=1; i--){
			if (tmpp.a[i]) return true;
		}
		ans+=tmpp.a[0];
		if (ans>=n) return true; 
	}
	for (int k=0; k<=60; k++){
		int tmp=mid-k*b;
		if (tmp<a) break;
		int R=(tmp-a)/a;
		int L=max(0ll,(tmp-b)/a);
		Bigint a=C(R+k+1,k+1);
		Bigint b=C(L+k,k+1);
		for (int i=0; i<W; i++){
			a.a[i]-=b.a[i];
		}
		for (int i=0; i+1<W; i++){
			if (a.a[i]<0) a.a[i]+=M,a.a[i+1]--;
		}
		for (int i=W-1; i>=1; i--){
			if (a.a[i]>0) return true;
		}
		ans+=a.a[0];
		if (ans>=n) return true;
	}
	return false;
}
signed main(){
	freopen("allergy.in","r",stdin);
	freopen("allergy.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int t; cin>>t;
	while (t--){
		cin>>n>>a>>b;
		if (n==1){
			cout<<"0\n";
			continue;
		}
		int tmp=log2(n); tmp++; 
		int l=a,r=b*tmp;
		bint tmpp=a; tmpp*=n;
		if (tmpp<r) r=tmpp;
		while (l<r){
			int mid=(l+r+r)/3;
			if (check(mid)) r=mid;
			else l=mid+1;
		}
		cout<<l<<"\n";
	}
}
```
