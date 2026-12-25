我们考虑只有一种操作的时候怎么做。

我这里用的是操作一。

首先所有数必须非正，否则无解。

然后父亲必须非严格大于儿子，因为父亲加，儿子必定加，反之则不是，为了让二者相等，所以需要父亲非严格大于儿子。

这是后考虑证明存在操作。

考虑数学归纳法，证明一个满足条件的树可以让所有节点都和根一个值。

一个节点显然。

对于一个树，我们先对于其儿子的子树进行操作，然后再分别对于每个儿子子树加到和根一样，证毕。

发现操作具有交换律，所以我们先进行操作二，在进行操作一。

我们问题变成了进行若干次操作二，使得这棵树非正且父亲非严格大于儿子。

考虑树上 DP 的思想。

我们在操作时发现儿子操作了，父亲必定操作。

我们考虑对于儿子子树都完成了操作使得符合条件的情况下操作次数最小，因为多了就不容易在父亲的转移与判定中成功了。

此时我们记录总的操作次数，然后让当前节点减去。

如果此时根已经比一个儿子小了，报告无解，因为之后无论怎么操作，我们都无法挽回。

如果当前根比 $0$ 大，就考虑进行若干次操作变为 $0$。

然后这些操作在根后进行后要分给儿子子树进行。

我们可以证明一个子树合法所需要的操作次数为一个区间，在进行最少此操作后，满足均非正，之后也不会影响。

然后一直操作，如果发现儿子不得已大于父亲，之后也无法挽回，得证。

我们发现要分给儿子子树查看是否能分就要维护最多操作次数。

考虑已经知道了最少。

最多操作次数有可能正无穷，当且仅当只有一个儿子且也是最多为正无穷，否则早晚会导致根迫不得已比儿子小。

然后对于非无穷的情况，我们可以二分。

左边界为最少操作次数，右边界为儿子操作次数之和（如果有正无穷，这里要特别注意右边界是一个极大值），这样判定时不用担心儿子分不完操作。

判定首先让根减去操作次数。

然后每个儿子要保证小于等于根，同时满足在操作次数区间，看操作是否还够分，不够分报告判定失败，如果能分就判定成功。

时间复杂度 $O(n\log(\max a_i))$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int fa[100009];
struct st{
	int v,ne;
}sd[100009];
int h[100009];
int inn;
void add(int u,int v){
	sd[++inn].v=v;
	sd[inn].ne=h[u];
	h[u]=inn;
}
int a[100009];
int n;
int l[100009];
int r[100009];
bool check(int x,int t){
	int z;
	z=a[t]-x;
	for(int i=h[t];i;i=sd[i].ne){
		x-=max(l[sd[i].v],a[sd[i].v]-z);
		if(a[sd[i].v]-z>r[sd[i].v]){
			return 0;
		}
	}
	return (x<0?0:1);
}
void dfs(int t){
	if(!h[t]){
		l[t]=max(a[t],0ll);
		r[t]=1e18;
		return;
	}
	int sum;
	sum=0;
	for(int i=h[t];i;i=sd[i].ne){
		dfs(sd[i].v);
		if(l[sd[i].v]==1e18){
			l[t]=1e18;
			return;
		}
		sum+=l[sd[i].v];
	}
	int p;
	p=a[t];
	p-=sum;
	if(p>0){
		for(int i=h[t];i;i=sd[i].ne){
			if(r[sd[i].v]==1e18){
				p=0;
				break;
			}
			p-=r[sd[i].v]-l[sd[i].v];
		}
		if(p>0){
			l[t]=1e18;
			return;
		}
		p=0;
	}
	for(int i=h[t];i;i=sd[i].ne){
		if(p<a[sd[i].v]-l[sd[i].v]){
			l[t]=1e18;
			return;
		}
	}
	l[t]=a[t]-p;
	if(r[sd[h[t]].v]==1e18&&!sd[h[t]].ne){
		r[t]=1e18;
		return;
	}
	int ss;
	ss=0;
	for(int i=h[t];i;i=sd[i].ne){
		ss+=r[sd[i].v];
		if(ss>=1e18){
			ss=1e18;
		}
	}
	int ll,rr;
	ll=l[t],rr=ss;
	while(ll<rr){
		int mid;
		mid=ll+rr+1;
		mid>>=1;
		if(check(mid,t)){
			ll=mid;
		}else{
			rr=mid-1;
		}
	}
	r[t]=ll;
}
void _main(){
	cin>>n;
	inn=0;
	for(int i=0;i<=n+3;i++){
		h[i]=0;
		l[i]=r[i]=a[i]=fa[i]=0;
	}
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		add(fa[i],i);
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	dfs(1);
	cout<<(l[1]==1e18?"Shuiniao":"Huoyu")<<endl;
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
