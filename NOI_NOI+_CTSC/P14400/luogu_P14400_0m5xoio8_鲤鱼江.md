可能是我写得太笨了，被卡了一会儿空间。

考虑全局问题怎么做，不难发现在这个题里我们可以多套一个 $\sqrt n$ 来变到区间问题上。

我们用一个 `multiset` 存所有操作的 $x$，然后从 $1$ 开始遍历，假如当前遍历到了 $i$，我们分讨：
1. 如果 `multiset` 中的最小值 $<a_i$，将那个最小值与 $a_i$ 交换。
2. 否则不进行任何操作。

这个过程明显是对的，大致思路是注意到对于第一个位置，我们只会保留所有 $x$ 的最小值，并把最小值换成 $a_1$，然后递归地去证明。

这个过程是非常优雅的，它体现了这个操作具有一定的交换律，任意交换两次操作对于每个点的决策域都没改变。

这是维护每个 $a_i$ 具体值的做法，如果我们不需要维护具体值，只需要算最后的 $x$ 呢？注意到操作结束后，最后的 $x$ 一定会变为全局最大值，只需要拿个 `priority_queue` 就好了。

那这个问题就可以拓展到分块上了，对于散块，我们用离线维护每个位置具体值的做法，对于整块，我们用 `priority_queue` 维护一下块内最大值就行了。

$O(q\sqrt n\log n)$ 是容易的，块长稍微开大一点。

```cpp
#include<bits/stdc++.h>

using namespace std;
typedef priority_queue<int> Qmax;
typedef priority_queue<int,vector<int>,greater<int> > Qmin;

const int N=4e5+10,lenth=1200;
int a[N],n,m,pos[N],lpos[N],rpos[N],tot;
vector < int > s[N];Qmax q[N];multiset < int > t;

inline void pushdown(int now){
	t.clear();for(int x:s[now]) t.emplace(x);s[now].clear();
	if(!t.empty()) for(int i=lpos[now];i<=rpos[now];++i) if(a[i]>*t.begin()){t.emplace(a[i]);a[i]=*t.begin();t.erase(t.begin());}
}
inline void pushup(int now){
	while(!q[now].empty()) q[now].pop();
	for(int i=lpos[now];i<=rpos[now];++i) q[now].push(a[i]);
}
inline int ask(int l,int r,int x){
	int st=pos[l],ed=pos[r];
	if(st==ed){
		pushdown(st);
		for(int i=l;i<=r;++i){
			if(a[i]>x) swap(a[i],x);
		}
		pushup(st);
	}else {
		pushdown(st);pushdown(ed);
		for(int i=l;i<=rpos[st];++i) if(a[i]>x) swap(a[i],x);
		for(int i=st+1;i<ed;++i){
			if(q[i].top()<=x) continue;
			s[i].emplace_back(x);q[i].push(x);x=q[i].top();q[i].pop(); 
		}
		for(int i=lpos[ed];i<=r;++i) if(a[i]>x) swap(a[i],x);
		pushup(st);pushup(ed);
	}
	return x;
}

int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m;for(int i=1;i<=n;++i){cin>>a[i];rpos[pos[i]=(i-1)/lenth+1]=i;}
	tot=pos[n];for(int i=1;i<=tot;++i) lpos[i]=(i-1)*lenth+1;
	for(int i=1;i<=tot;++i) for(int j=lpos[i];j<=rpos[i];++j) q[i].push(a[j]);
	for(int i=1,l,r,x;i<=m;++i){
		cin>>l>>r>>x;
		if(l<=r) cout<<ask(l,r,x)<<'\n';
		else {x=ask(l,n,x);cout<<ask(1,r,x)<<'\n';}
	}
	return 0;
}
```
