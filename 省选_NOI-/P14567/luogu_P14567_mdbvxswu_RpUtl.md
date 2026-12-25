记 $w(l,r)$ 为区间 $[l,r]$ 的价值。首先有一个性质,对于两个合法区间 $[L,R],[l,r]$，若 $L\le l\le r\le R$，则有 $w(L,R)\ge w(l,r)$。

依据这个设计贪心算法，枚举哪个位置 $x$ 可能在答案区间中出现，然后把所有 $c_x=c_y$ 的 $y$ 加入队列，再将 $[\min y,\max y]$ 之间的所有元素都加入队列。重复这个过程，做一个类似 BFS 的东西。

实际上就是保证区间合法的情况下尽可能小的去扩展区间，枚举起始点 $x$ 为 $O(n)$，整个扩展过程可以做到 $O(n)$，复杂度为 $O(n^2)$。

考虑优化这个过程，使用分治算法，设当前分治区间为 $[l,r]$，区间中点为 $mid$。

令 $x=mid$ 做上面的过程，然后继续分治 $[l,mid],[mid+1,r]$，这样做和上面的做法本质相同，都是 $O(n^2)$。

增加核心优化：若扩展过程中出现 $\max y>r$ 或 $\min y<l$ 的情况，则直接结束当前层的扩展，因为这样会跨越上面某一层分治区间的中点，而跨越这个中点的答案已经计算过了。

所以每一个分治区间扩展的复杂度不和全局相关而是只和当前分治区间的长度有关，根据主定理，复杂度降为 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10;
typedef long long ll;
int n,c[N],L[N],R[N],m,top,tot;
ll f[N],v[N],ans=4e18;
queue<int>q;
ll calc(int l,int r){
	ll res=0;
	for(int i=l;i<=r;i++)res+=v[i]*f[i-l+1];
	return res;
}
void solve(int l,int r){
	int mid=(l+r)>>1,i=mid,j=mid;
	while(q.size())q.pop();
	q.push(c[mid]);bool flag=0;
	while(q.size()){
		int x=q.front();q.pop();
		if(L[x]<l||r<R[x]){
			flag=1;
			break;
		}else{
			for(int k=i-1;k>=L[x];k--)q.push(c[k]);
			for(int k=j+1;k<=R[x];k++)q.push(c[k]);
			i=min(i,L[x]),j=max(j,R[x]);
		}
	}
	if(!flag)ans=min(ans,calc(i,j));
	if(l==r)return;
	else solve(l,mid),solve(mid+1,r);
	return;
}
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<=n;i++)scanf("%lld",c+i);
	for(int i=1;i<=n;i++)scanf("%lld",v+i);
	for(int i=1;i<=n;i++)scanf("%lld",f+i);
	for(int i=1;i<=n;i++){
		if(!L[c[i]])L[c[i]]=i;
		R[c[i]]=i;
	}
	solve(1,n);
	printf("%lld\n",ans);
	return 0;
}
```


虽然 $n\le 10^6$，但明显跑不满，所以还是很快的。

如有错误，请指出。
