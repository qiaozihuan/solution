贪心还是太权威了，不知道为什么我会质疑它的正确性，再也不敢诋毁贪心了。

首先用差分处理完区间为 $0$ 的限制后重新标号，后面所涉及的区间都是全 $1$ 的。顺便把填满的情况特判掉。

考虑贪心求出最小的代价 $c$，也就是至少需要多少个守卫就可以满足所有限制。贪心流程如下：把限制按照左端点升序排序，然后从左到右进行扫描，遇到右端点且该限制仍存在就把这个位置计入答案，并清空包含这个点的所有限制，最优性显然。

如果 $c < k$ 的话，那么容易发现除了长度为 $1$ 的区间，对于其它点都一定存在不选它的方案。证明也很简易，随便拉出一组最小方案的选点，只需进一步考虑这些点，由于对于任意点都可以删除它并把与其相邻的点加入，这样做对长不为 $1$ 的区间一定不影响合法性，因此得证。

由于题目保证有解，那么现在一定有 $c=k$，考虑对正反都做一遍贪心(反着做的时候要对调左右端点，降序排序)，两种方案位置的交集就是必须出现的位置。

看起来很假，但细想一下会发现一定是正确的。

考虑这种算法可能出现问题当且仅当一个位置是不必要的且这个位置在两次贪心中都被选中，不妨设这个点下标为 $pos$，它对应的两个区间分别为 $[L,pos],[pos,R]$，由于正着贪心会选中 $pos$,那么一定不会存在右端点在 $[L,pos)$ 之间的限制，同理，也不存在左端点在 $(pos,R]$ 之间的限制，那么此时不选择 $pos$ 势必会引起答案的增加，但这样会违背 $k$ 的限制，所以这样的位置一定是必要的，那么该算法的正确性就得到了证明。

实现是简易的，复杂度线性。

附上代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
template <typename T>
void in(T &x){
	char c=getchar(), f=1;
	while ((c<'0' || c>'9') && c!='-') c=getchar();
	if (c=='-') f=-1, c=getchar();
	for (x=0; c>='0' && c<='9'; c=getchar())
		x=x*10+c-'0';
	x*=f;
}
const int N=1e5+5;
int n,k,m,cnt,d[N],vis[N],res,s[N],used[N],f1[N],f2[N],p[N];
struct Node{int l,r;}a[N];
vector<int>L[N],R[N],fix;
stack<int>t;
int main(){
	in(n);in(k);in(m);
	res=n;
	int op,l,r;
	for(int i=1;i<=m;i++){
		in(l);in(r);in(op);
		if(op==0)d[l]++,d[r+1]--;
		else a[++cnt]={l,r};
	}
	for(int i=1;i<=n;i++){
		d[i]+=d[i-1];
		if(d[i])res--;
		else s[i]=1;
		s[i]+=s[i-1];
		if(s[i]!=s[i-1])p[s[i]]=i;
	}
	if(k==res){for(int i=1;i<=n;i++)if(d[i]==0)printf("%d\n",i);return 0;}
	for(int i=1;i<=cnt;i++){
		a[i].l=s[a[i].l-1]+1;a[i].r=s[a[i].r];
		if(a[i].l==a[i].r){
			if(!used[a[i].l]){used[a[i].l]=1,fix.push_back(a[i].l);}
		}
		L[a[i].l].push_back(i);R[a[i].r].push_back(i);
	}
	int mn=0;
	for(int i=n;i;i--){
		for(auto x:R[i])t.push(x);
		bool flag=0;
		for(auto x:L[i])if(!vis[x])flag=1;
		if(flag){
			mn+=f1[i]=1;
			while(!t.empty()){vis[t.top()]=1;t.pop();}
		}
	}
	if(mn<k){
		int len=fix.size();
		if(len==0)printf("-1");
		else for(auto x:fix)printf("%d\n",p[x]);
		return 0;
	}
	mn=0;
	for(int i=1;i<=cnt;i++)vis[i]=0;
	for(int i=1;i<=n;i++){
		for(auto x:L[i])t.push(x);
		bool flag=0;
		for(auto x:R[i])if(!vis[x])flag=1;
		if(flag){
			mn+=f1[i];
			if(f1[i])printf("%d\n",p[i]);
			while(!t.empty()){vis[t.top()]=1;t.pop();}
		}
	}
	if(mn==0)cout<<-1;
	return 0;
}
```
