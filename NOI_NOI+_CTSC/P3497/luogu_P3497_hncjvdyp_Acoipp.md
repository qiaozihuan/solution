给一种比较新颖且暴力的做法。

# **分析**



题面同 NOIP 双栈排序，即给定两个栈，你需要对每个元素依次选择它添加到哪个栈里面，最后存在一种出栈方式使得出栈元素依次为 $1 \sim n$。数据范围：$1 \le n \le 10^5$。

首先我们得知道对于两个元素在什么情况下不能放在一起，若这两个元素的下标为 $i,j$，那么若存在 $k$ 使得满足 $i<j<k$ 且 $a_k < a_i < a_j$，那么 $a_i,a_j$ 不能在一个栈里面。

证明很简单：如果它们放在一个栈，因为 $a_i<a_j$，那么 $a_i$ 一定在 $a_j$ 前出栈，又因为 $a_k < a_i$，那么 $a_k$ 一定在 $a_i$ 前出栈，又因为 $i<j<k$，所以 $a_i$ 在 $a_j$ 前入栈，$a_k$ 在 $a_j$ 后入栈，故在 $a_k$ 出栈前 $a_i$ 不能出栈，导致 $a_i$ 和 $a_j$ 不能按顺序出栈。

且其余情况肯定有解。

考虑在所有不能放在同一个栈的 $i,j$ 连一条边，那么最后二分图染色判定一下即可。

确保字典序最小则可以对于当前 $a_i$，如果没有染色，那么就优先加入到第一个栈，然后对于它所在连通块的二分图分类染色即可。

时间复杂度是：$O(n^2)$；空间复杂度是：$O(n^2)$。

接下来考虑优化：

我们发现对于每个 $i$，合法的 $j$ 一定在 $[i+1,k-1]$ 这个区间内，$k$ 是最大的不超过 $n$ 的满足 $\min_{l=k}^n a_l < i$ 的数字。如果不存在 $k$，那么 $j$ 也不存在。

这个区间可以通过二分求出来，然后我们需要将 $i$ 和 $j \in [i+1,k-1],a_i<a_j $ 连边。

因为这是一个区间，自然地想到了线段树优化建图。

因为同时满足两个信息，考虑通过排序减少一个信息，那么我们按 $a_i$ 的大小排序，大的在前面，小的在后面，每个线段树上的节点都连向它的儿子节点，如果是叶子节点就不用连。（叶子节点 $[s,s]$ 的编号就是 $s$）

这样的话对于每个 $a_i$ 找到与之对应的 $k$ 然后区间连边，再把 $a_i$ 加入进线段树就可以了。（线段树最开始是一棵空树）

下面是一些细节：

- 区间连边的时候从一个点向区间连边边权是 $1$，线段树上的区间向节点连边边权是 $0$。
- 最后需要统计二分图的时候判定会有所不同，边权为 $1$ 表示端点的值不同，否则相同。
- 因为线段树区间向点连边会默认所有边的边权都为 $0$，且所有点的所属栈都相同，我们就需要在某个点向线段树区间连边时候，将线段树所代表的区间设为“可经过”，最后跑二分图染色的时候只经过“可经过”的点就会保证答案没有问题。
- 一个线段树上的点一旦可经过，那么它的儿子节点肯定都可以经过，所以还要像区间赋值一样用 $lazy$ 标记来存一下。
- 最后因为线段树每个节点在不同时刻代表的区间不一样，所以要对每个节点重新编号，连边的时候就连重新编号的节点，每次添加进一个元素都要重新编号。

这样的话时间复杂度和空间复杂度就降为 $O(n \log n)$ 了。

# **代码**

```cpp
#include<bits/stdc++.h>
#define ll int
#define N 100005
using namespace std;
ll n,a[N],i,j,k,temp,vis[N<<7],vis2[N<<7],pos[N<<7],b[N],p[N],mid,l,r,tr[N<<7],lazy[N<<7],tr_tot;
ll la[N<<7],ne[N<<7],z[N<<7],tot,to[N<<7];
string s1,s2;
inline void merge(ll a,ll b,ll c){
	tot++;
	ne[tot] = la[a],la[a] = tot,to[tot] = b,z[tot] = c;
	tot++;
	ne[tot] = la[b],la[b] = tot,to[tot] = a,z[tot] = c;
}
void dfs(ll x){
	for(ll i=la[x];i;i=ne[i]){
		if(!pos[to[i]]) continue;
		if(vis[to[i]]){
			if(z[i]==0&&vis[to[i]]!=vis[x]) temp=1;
			if(z[i]==1&&vis[to[i]]==vis[x]) temp=1;
		}
		else{
        //对边权分类讨论
			if(z[i]==0) vis[to[i]]=vis[x];
			if(z[i]==1) vis[to[i]]=-vis[x];
			dfs(to[i]);
		}
	}
}
void dfs2(ll x){
	for(ll i=la[x];i;i=ne[i]){
		if(!pos[to[i]]) continue;
		if(vis2[to[i]]) continue;
		else{
			if(z[i]==0) vis2[to[i]]=vis2[x];
			if(z[i]==1) vis2[to[i]]=-vis2[x];
			dfs2(to[i]);
		}
	}
}
inline void pushdown(ll p){
	//lazy标记下传
	if(tr[2*p]) lazy[2*p] |= lazy[p],pos[tr[2*p]] |= lazy[p];
	if(tr[2*p+1]) lazy[2*p+1] |= lazy[p],pos[tr[2*p+1]] |= lazy[p];
	lazy[p] = 0;
}
void add(ll x,ll s,ll t,ll p){
	if(s==t){
		tr[p] = x;
		return ;
	}
	pushdown(p);
	if(x<=(s+t)/2) add(x,s,(s+t)/2,2*p);
	else add(x,(s+t)/2+1,t,2*p+1);
	tr[p] = ++tr_tot;   //重编号
   //树上连边权为0的边
	if(tr[2*p]) merge(tr[p],tr[2*p],0);
	if(tr[2*p+1]) merge(tr[p],tr[2*p+1],0);
}
void query(ll l,ll r,ll s,ll t,ll p,ll c){
	if(!tr[p]) return ;
	if(l<=s&&t<=r){
		lazy[p] = 1;
		pos[tr[p]] = 1;
		merge(tr[p],c,1);  //连边权为1的边。
		return ;
	}
	pushdown(p);
	if(l<=(s+t)/2) query(l,r,s,(s+t)/2,2*p,c);
	if(r>(s+t)/2) query(l,r,(s+t)/2+1,t,2*p+1,c);
}
void solve(ll l,ll r,ll c){
	if(l>r) return ;
	query(l,r,1,n,1,c);
   //此处是直接连边，但是如果l>r就不连。
}
void dfstr(ll s,ll t,ll p){
	pushdown(p);
	if(s==t) return ;
	dfstr(s,(s+t)/2,2*p),dfstr((s+t)/2+1,t,2*p+1);
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n;
	tr_tot = n;
	for(i=1;i<=n;i++) cin>>a[i],b[a[i]]=i,pos[i]=1;
	p[n] = a[n];
	for(i=n-1;i>=1;i--) p[i]=min(p[i+1],a[i]);
	for(i=n;i>=1;i--){
		if(p[b[i]]<i){
			l=b[i],r=n;
			while(l<r){
				mid = (l+r+1)/2;
				if(p[mid]<i) l=mid;
				else r=mid-1;
			}
			solve(b[i]+1,l-1,b[i]);
		}
		add(b[i],1,n,1);
	}
	dfstr(1,n,1);
	for(i=1;i<=n;i++){
		if(!vis[i]){
			vis[i] = 1;
			dfs(i);
		}
	}
   //二分图判定
	if(temp){
		cout<<"NIE\n";
		return 0;
	}
	cout<<"TAK\n";
	for(i=1;i<=n;i++){
		if(!vis2[i]) vis2[i]=1,dfs2(i);
		if(vis2[i]==1) cout<<1<<" ";
		else cout<<2<<" ";
	}
	cout<<endl;
	return 0;
}
```
