考虑刻画某个对。

考虑从 $u$ 每次贪心跳最远到 $v$ 是一个方案。

$v$ 贪心跳最远到 $u$ 是一个方案。

如果一样那么方案数就是 $1$。

否则恰有一个不同，且不同的两个点相邻的时候方案数为 $2$。

双指针维护最大跳。

枚举这两个点，然后大力前缀和维护两个点跳跃关系是否都是互相最大，前缀和后缀和计算多少跳到这里即可。

复杂度线性。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,d;
int a[2000009];
int nxt[2000009];
int pre[2000009];
int P[2000009];
int N[2000009];
int jn_[2000009];
int sn[2000009];
int jp[2000009];
int sp[2000009];
void _main(){
	cin>>n>>d;
	for(int i=0;i<=n+2;i++){
		nxt[i]=pre[i]=P[i]=N[i]=jn_[i]=sn[i]=jp[i]=sp[i]=0;
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	int zz;
	zz=1;
	for(int i=1;i<=n;i++){
		while(a[i]-a[zz]>d){
			++zz;
		}
		pre[i]=zz;
	}
	zz=n;
	for(int i=n;i>=1;i--){
		while(a[zz]-a[i]>d){
			--zz;
		}
		nxt[i]=zz;
	}
	for(int i=1;i<=n;i++){
		if(pre[nxt[i]]==i){
			N[i]=nxt[i];
		}
		if(nxt[pre[i]]==i){
			P[i]=pre[i];
		}
	}
	for(int i=1;i<=n;i++){
		jn_[nxt[i]]++;
		jp[pre[i]]++;
	}
	for(int i=1;i<=n;i++){
		sn[i]=sn[P[i]]+jn_[i];
	}
	for(int i=n;i>=1;i--){
		sp[i]=sp[N[i]]+jp[i];
	}
	int ans;
	ans=0;
	for(int i=1;i<n;i++){
		if(pre[i+1]<i&&nxt[i]>i+1){
			int u,v;
			u=v=0;
			if(pre[i]!=pre[i+1]||!P[i+1]){
				u=jn_[i+1];
			}else{
				u=sn[i+1];
			}
			if(nxt[i]==i+1){
				u--;
			}
			if(nxt[i]!=nxt[i+1]||!N[i]){
				v=jp[i];
			}else{
				v=sp[i];
			}
			if(pre[i+1]==i){
				v--;
			}
			ans+=u*v;
		}
	}
	cout<<ans<<endl;
}
signed main(){
	int c,t;
	cin>>c>>t;
	while(t--){
		_main();
	}
	return 0;
} 
```
