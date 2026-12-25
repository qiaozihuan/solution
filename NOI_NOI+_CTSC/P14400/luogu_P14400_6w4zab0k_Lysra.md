### [P14400 [JOISC 2016] 回转寿司 / Sushi](https://www.luogu.com.cn/problem/P14400)

**标签：分块，堆**

### Solution

第一道黑 ds，太神秘了。

发现很难用任何数据去直接维护这个 $\text{chkmin}$ 后交换的操作，考虑只去维护序列整体的轮廓。

具体来讲，可以分块后每个块维护一个大根堆，因为在与一段数整体进行操作后，操作等价于将最大值与 $v$ 进行比较并尝试交换。

因此处理整块的时候，直接拿每块堆顶的元素模拟操作即可。

然后处理散块，这个很难搞，因为我们只知道这个块中有哪些数，但不知道每个数具体在哪儿。

我们现在只知道它作为整块与哪些 $v$ 进行过操作，怎样倒推出块内每个元素呢？

注意到此时其实等价于将多个 $v$ 同时放到每个人面前进行操作，那么这个元素肯定是尽可能选 $\min$，所以我们可以用一个小根堆维护作为整块时之前的 $v$，然后暴力模拟整个块后重构。

至此就做完了，$O(q\sqrt n\log n)$ 跑 9s 绰绰有余。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
using namespace std;
const int B=600;
int n,m,l[N],r[N],bel[N],a[N];
priority_queue<int>q[N/B];
priority_queue<int,vector<int>,greater<int> >p[N/B];
int solve(int x,int y,int v){
	int L=bel[x],R=bel[y];
	if(L==R){
		for(int i=l[L];i<=r[L];i++){
			p[L].push(a[i]);
			a[i]=p[L].top(),p[L].pop();
		}
		while(!p[L].empty()) p[L].pop();
		while(!q[L].empty()) q[L].pop();
		for(int i=x;i<=y;i++)
			if(a[i]>v) swap(a[i],v);
		for(int i=l[L];i<=r[L];i++) q[L].push(a[i]);
		return v;
	}
	for(int i=l[L];i<=r[L];i++){
		p[L].push(a[i]);
		a[i]=p[L].top(),p[L].pop();
	}
	while(!p[L].empty()) p[L].pop();
	while(!q[L].empty()) q[L].pop();
	for(int i=x;i<=r[L];i++)
		if(a[i]>v) swap(a[i],v);
	for(int i=l[L];i<=r[L];i++) q[L].push(a[i]);
	for(int i=L+1;i<R;i++){
		p[i].push(v),q[i].push(v);
		v=q[i].top(),q[i].pop();
	}
	for(int i=l[R];i<=r[R];i++){
		p[R].push(a[i]);
		a[i]=p[R].top(),p[R].pop();
	}
	while(!p[R].empty()) p[R].pop();
	while(!q[R].empty()) q[R].pop();
	for(int i=l[R];i<=y;i++)
		if(a[i]>v) swap(a[i],v);
	for(int i=l[R];i<=r[R];i++) q[R].push(a[i]);
	return v;
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i],bel[i]=(i-1)/B+1;
		q[bel[i]].push(a[i]);
	}
	for(int i=1;i<=n;i++) r[bel[i]]=i;
	for(int i=n;i;i--) l[bel[i]]=i;
	r[bel[n]]=n; int L,R,v;
	while(m--){
		cin>>L>>R>>v;
		if(L>R) cout<<solve(1,R,solve(L,n,v))<<endl;
		else cout<<solve(L,R,v)<<endl;
//		for(int i=1;i<=n;i++) cout<<a[i]<<" ";cout<<endl;
	}
	return 0;
}
```
