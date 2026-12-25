本题显然有平凡的线性做法。

我们只关心种数在所有区间的出现次数是 $0$ 还是 $m$ 还是都不是。

将其记作 $c_i$。

枚举 $k$ 的时候整一个指针表示当前答案，然后维护一个当且最优答案，每次指针如果找到 $c_i=m$ 直接跳走，最后到的地方是 $c_i=1$ 不更新答案，否则更新答案，然后 $c_i$ 改成 $m$。

考虑计算 $c_i$。

首先考虑是否出现过，做一个差分维护每个下标是否出现过，然后随便处理一下就行。

考虑是否某次没出现过，考虑对于两个包含的区间，我们只关心小的，然后双指针维护即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int mi[1000009];
int ma[1000009];
int n;
int c[2000009];//0,2,1
int a[1000009];
inline void prt(){
	int zz;
	zz=0;
	int ans;
	ans=-1;
	for(int i=0;i<=n;i++){
		while(c[zz]==2){
			++zz;
		}
		if(c[zz]==0){
			ans=zz;
		}
		cout<<ans<<"\n";
		c[zz]=2; 
	}
	cout<<endl;
}
int b[1000009];
bool z[1000009];//没出现过?//l~r min,then l->max
bool s[1000009];//出现过？ l->min
int g[1000009];

signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int m;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	while(m--){
		int l,r;
		cin>>l>>r;
		ma[r]=max(ma[r],l);
		if(!mi[r]){
			mi[r]=l;
		}else{
			mi[r]=min(mi[r],l);
		}
	}
	for(int i=1;i<=n;i++){
		g[i]=max(g[i-1],ma[i]);
	}
	for(int i=1;i<=n;i++){
		if(!g[i]){
			continue;
		}
		if(!g[i-1]){
			for(int j=g[i];j<=i;j++){
				b[a[j]]++;
			}
			for(int j=0;j<=n;j++){
				if(!b[j]){
					z[j]=1;
				}
			}
			continue;
		}
		b[a[i]]++;
		for(int j=g[i-1];j<g[i];j++){
			b[a[j]]--;
			if(!b[a[j]]){
				z[a[j]]=1;
			}
		}
	}
	for(int i=1;i<=n;i++){
		g[i]=0;
	}
	for(int i=1;i<=n;i++){
		if(mi[i]){
			g[mi[i]]++,g[i+1]--;
		}
	}
	for(int i=1;i<=n;i++){
		g[i]+=g[i-1];
		if(g[i]){
			s[a[i]]=1;
		}
	}
	for(int i=0;i<=n;i++){
		if(!z[i]){
			c[i]=2;
		}else if(!s[i]){
			c[i]=0;
		}else{
			c[i]=1;
		}
	}
	prt();
	return 0;
}
```
