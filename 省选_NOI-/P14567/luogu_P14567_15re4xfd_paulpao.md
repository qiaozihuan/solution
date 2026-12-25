一种很好理解的神奇做法，思想类似于点分治。

对于任意一段区间 $[l,r]$，记 $mid=[\frac{l+r}{2}]$，则对于其中的合法区间，有三种情况:

- 经过中点 $mid$。

- 被 $[l,mid-1]$ 包含。

- 被 $[mid+1,r]$ 包含。

后两类可以直接分治，因此我们只需考虑第一类。

显然，如果 $[l,r]$ 与 $[L,R]$ 均为合法区间且 $L\le l\le r\le R$，则 $[l,r]$ 的价值必定小于 $[L,R]$ 的价值，这是因为 $f$ 单调不减，因此对于 $[l,r]$ 中每个 $v_i$ 在计算贡献时都乘上了一个更大的数。

因此我们只需计算过 $mid$ 的最小合法区间即可，考虑记录每种颜色的第一次出现位置和最后一次出现位置，每轮扩展枚举上一轮扩展的区间中的每个数的颜色进行扩展，详见代码注释。

时间复杂度 $O(n\operatorname{log}n)$。

Code:

```cpp
#include<iostream>
#define int long long
using namespace std;
int n;
const int N=1e6+5;
int c[N],v[N],f[N];
int fr[N],la[N];
int ans=1e18;
void dfs(int l,int r){
	if(l>r) return;
	
	int mid=(l+r)>>1;
	int ll=fr[c[mid]],rr=la[c[mid]];//上一轮扩展后的区间 
	int nll=ll,nrr=rr;//本轮扩展的新区间 
	int oll,orr;//上一轮扩展前的区间 
	if(ll<l or rr>r){//这个剪枝很重要，不加直接卡成平方 
		if(l!=r)dfs(l,mid-1);
		if(l!=r)dfs(mid+1,r);
		return;
	} 
	for(int i=ll;i<=rr;i++){
		nll=min(nll,fr[c[i]]);//新区间左端点就是所有区间内颜色第一次出现的位置的最小值 
		nrr=max(nrr,la[c[i]]);
	}
	oll=ll,orr=rr;
	ll=nll,rr=nrr;
	while(true){
//		cout<<l<<" "<<r<<" "<<ll<<' '<<rr<<endl;
		for(int i=ll;i<=oll-1;i++){//只考虑新扩展的区间 
			nll=min(nll,fr[c[i]]);
			nrr=max(nrr,la[c[i]]);
		}
		for(int i=orr+1;i<=rr;i++){
			nll=min(nll,fr[c[i]]);
			nrr=max(nrr,la[c[i]]);
		}
		if(nll<l or nrr>r) break;
		if(nll==ll && nrr==rr){
			
			int anss=0;
			for(int i=ll;i<=rr;i++){
				anss+=v[i]*f[i-ll+1];
			}
			
			ans=min(ans,anss);
			break;
		}
		oll=ll;
		orr=rr;
		ll=nll;
		rr=nrr;
	}
	if(l!=r)dfs(l,mid-1);
	if(l!=r)dfs(mid+1,r);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>c[i];
		if(!fr[c[i]]) fr[c[i]]=i;
		la[c[i]]=i;
	}
//	for(int i=1;i<=n;i++){
//		cout<<fr[i]<<" ";
//	}
//	cout<<endl;
//	for(int i=1;i<=n;i++){
//		cout<<la[i]<<" ";
//	}
//	cout<<endl;
	for(int i=1;i<=n;i++){
		cin>>v[i];
	}
	for(int i=1;i<=n;i++){
		cin>>f[i];
	}
	dfs(1,n);
	cout<<ans;
	return 0;
}
```
