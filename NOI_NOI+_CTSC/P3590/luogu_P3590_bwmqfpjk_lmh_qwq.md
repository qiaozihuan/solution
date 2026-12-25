只出现一种字符是简单的，下只考虑三种字符出现次数不同的情况。

考虑对三种字符出现次数算前缀和，令 $A_i,B_i,C_i$ 为 `S,B,C` 三种字符出现次数（注意 `S` 对应 $A$），$a_i=A_i-B_i,b_i=B_i-C_i,c_i=C_i-A_i$，则我们的目标转化为找到 $r-l$ 最大的 $(l,r)$ 使得 $a_l\ne a_r,b_l\ne b_r,c_l\ne c_r$。

把 $(a_i,b_i,c_i)$ 放到一个空间内，$O(n)$ 枚举右端点。显然我们需要剔除无用的状态，优先使用更小的 $i$ 作为左端点。

三维的情况不太好搞，先考虑一维的情况。如果两个点重合那么当然删除编号更大的一个，如果没有这样的重合点，那么显然两个点足以覆盖一整条直线。

二维的情况下，把两条坐标轴上各放两个点，则只有原点没有被覆盖；现在再放第五个点，就必须放在坐标轴以外，就可以覆盖原点了。

三维的情况下，类似地，在 $x=0,y=0,z=0$ 三个平面上各放五个点，最后一个点就必须放在平面外，需要十六个点。

这样我们就把有效状态剔除到 $O(1)$ 个，可以在 $O(n)$ 的复杂度内解决。

如果利用 $a_i+b_i+c_i=0$ 的性质，可以获得更优的常数，但没必要。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lson (u<<1)
#define rson (u<<1|1)
const ll N=1000007;
ll n,m,ans,a[N],b[N],c[N],stk[N],top;
char s[N];
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>(s+1);
	for (ll l=1,r=1;l<=n;l=r){
		while(r<=n&&s[r]==s[l]) ++r;
		ans=max(ans,r-l);
	}
	for (int i=1;i<=n;++i){
		a[i]=a[i-1];b[i]=b[i-1];c[i]=c[i-1];
		if (s[i]=='S'){++a[i];--b[i];}
		else if (s[i]=='B'){++b[i];--c[i];}
		else{++c[i];--a[i];}
	}
	top=1;
	for (int i=1;i<=n;++i){
		for (ll j,_=1;_<=top;++_){
			j=stk[_];
			if (a[i]!=a[j]&&b[i]!=b[j]&&c[i]!=c[j]){ans=max(ans,i-j);break;}
		}
		if (top==16) continue;
		ll fx=0,fy=0,fz=0,fxy=0,fxz=0,fyz=0,fxyz=0;
		for (int j,_=1;_<=top;++_){
			j=stk[_];
			fx+=(a[i]==a[j]);
			fy+=(b[i]==b[j]);
			fz+=(c[i]==c[j]);
			fxy+=(a[i]==a[j]&&b[i]==b[j]);
			fxz+=(a[i]==a[j]&&c[i]==c[j]);
			fyz+=(b[i]==b[j]&&c[i]==c[j]);
			fxyz+=(a[i]==a[j]&&b[i]==b[j]&&c[i]==c[j]);
		}
		if (fxyz||fxy>=2||fxz>=2||fyz>=2||fx>=5||fy>=5||fz>=5) continue;
		stk[++top]=i;
	}
	cout<<ans<<endl;
	return 0;
}
```
